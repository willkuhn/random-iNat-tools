# Puddling behavior

A live overview of iNaturalist observations tagged with the observation field [Puddling behavior?](https://www.inaturalist.org/observation_fields/23279) (field ID 23279), the tag used by the [Puddling behavior](https://www.inaturalist.org/projects/puddling-behavior) project.

**[Open the dashboard »](https://willkuhn.github.io/random-iNat-tools/tools/puddling-behavior/)** · [Great Smoky Mountains National Park](https://willkuhn.github.io/random-iNat-tools/tools/puddling-behavior/?place_id=72645)

## What it does

Puddling is when butterflies, bees, and other insects gather on wet ground, dung, sweat, and the like, apparently taking up salts and minerals. The Puddling behavior project's helpers look through observations and tag the ones that show it with the field Puddling behavior?, set to `yes`, `maybe`, `no` (puddling-adjacent, kept as an example), or `can't be determined`. This dashboard shows where that tagging stands for any search:

- **Tagged observations:** how many have each value, with links to each set on iNaturalist, and a bar showing the split.
- **Since your last visit:** how much each count has changed since you last opened the page with the same search. This is remembered in your browser only, and reloads within 30 minutes count as the same visit.
- **The Puddling behavior project:** tagged observations not yet in the project, tagged ones in it, and observations people added to the project that nobody has tagged yet.
- **What's puddling:** the taxa with the most yes (or maybe, or any) observations, and the same grouped by order or by family (two tabs). The common insect orders have a silhouette.
- **Month observed:** yes and maybe observations by month, all years combined.
- **Observers:** how many people's observations are tagged, and the 20 with the most.

The data come from iNaturalist each time the page loads. Add `refresh=10` to the address to reload every 10 minutes, for a screen left open.

### Loaded only when you ask

These take more requests, so each has its own button:

- **Sweep progress:** for each login you enter, how many observations of insects (or the search's taxon) in the search that person has marked as reviewed in iNaturalist's [Identify](https://www.inaturalist.org/observations/identify), with a link to continue in Identify. Adding an observation field doesn't mark an observation as reviewed; identifying it, ticking "Reviewed," or "Mark all as reviewed" does. So this tracks a sweep only for people who mark observations as they go, and it also counts observations they reviewed for other reasons.
- **Year observed and quality grade.**
- **Every tagged observation:** loads each one, which is the only way to see who tagged it. Shows a table of taggers by value, a sortable table of observations, and a CSV download.
- **In the project, not tagged yet:** loads the project's observations in the search and lists the ones without a value, with links to open them on iNaturalist or in Identify.

## How to use it

Open it as is to see every tagged observation, or narrow it with the search boxes: a place ID, a project, an observer, a taxon, dates, or any other iNaturalist search parameter in **Other search parameters**, written like a URL query (`month=6,7&quality_grade=research`). Press **Load**; the address bar keeps the search, so you can bookmark or share it.

## URL parameters

Every parameter in the page's URL except `sweepers`, `refresh`, and `group` is passed to iNaturalist's [observation search](https://api.inaturalist.org/v2/docs/#/Observations/get_observations) as is. The tool adds the field filter itself, and ignores `fields`, `per_page`, `page`, `order`, `order_by`, `id_above`, and `only_id`.

| Parameter | Meaning | Example |
|:----------|:--------|:--------|
| `place_id` | iNaturalist place ID | `72645` |
| `project_id` | Project ID or slug | `puddling-behavior` |
| `user_id` | Observer login or ID | `willkuhn` |
| `taxon_id` | Taxon ID | `47201` |
| `d1`, `d2` | Observed on or after, on or before | `2025-01-01` |
| `sweepers` | Logins for the sweep progress panel, comma-separated. Not sent to iNaturalist. | `lrussoutk,willkuhn` |
| `refresh` | Reload the page every this many minutes (at least 5). A hidden tab waits until it's shown. Not sent to iNaturalist. | `10` |
| `group` | `family` opens What's puddling on the By family tab (the default is by order). Not sent to iNaturalist. | `family` |
| anything else | Any other observation search parameter, such as `month`, `year`, `quality_grade`, or `locale` | `month=6,7` |

## How it uses the iNaturalist API

The page asks iNaturalist for counts and summaries instead of downloading observations, so a load takes about the same number of requests however many observations are tagged.

- **On load (about 12 requests, sent one per second; the headline numbers appear in about 5 seconds):**
  - `GET /v2/observations?field:Puddling behavior?=&per_page=0`: the total
  - the same with each value (`=yes`, `=maybe`, `=no`, `=can't be determined`): 4 counts
  - `not_in_project=318803` and `project_id=318803` counts for the project tiles (3 when the search names another project)
  - `GET /v2/observations/species_counts` (500 taxa per request) and `GET /v2/taxa?id=...&rank=order,family` (200 ancestors per request) for the orders and families; switching between the order and family tabs sends no requests
  - `GET /v2/observations/histogram?interval=month_of_year`, for yes and for maybe
  - `GET /v2/observations/observers`
- **On request:** sweep progress 1 request plus 2 per person (`/v2/users/{login}`, then `reviewed=true&viewer_id=...`); year and quality grade 2 (`/v2/observations/histogram?interval=year`, `/v2/observations/quality_grades`); every tagged observation 1 per 200 observations (20 for the 3,948 in Great Smoky Mountains National Park in December 2026); the project's untagged observations 1 per 200 observations in the project. These two refuse more than 10,000 observations.
- **Fields:** the `fields` parameter asks only for what's shown.
- **Sign-in:** not needed. All data is public.

## Limitations

- **No dates for tags.** iNaturalist doesn't record when a field value was added, so there's no chart of tagging progress over time, and months and years are when the observation was made. "Since your last visit" is the stand-in.
- **Who tagged an observation** is only in each observation's own record, so it's only available after loading every tagged observation.
- **Observations nobody has looked at can't be counted.** iNaturalist can't search for observations without a field. The sweep panel's reviewed counts are the closest measure.
- **Observations tagged in a comment instead of the field** (for observers who block observation fields) aren't counted: iNaturalist can't search comments.
- **Taxa counts** follow iNaturalist's species lists: an observation identified only to a group that also has finer identifications in the list isn't counted, so the taxa, orders, and families can add up to a little less than the total. The page says by how much.
- **Combining projects:** iNaturalist can't require two projects at once, so a search that names a project other than Puddling behavior counts the project tiles by subtraction and can't list the project's untagged observations.
- iNaturalist's search index can lag a few minutes behind edits.

## Credits

The order silhouettes are from [PhyloPic](https://www.phylopic.org/), all dedicated to the public domain (CC0 1.0), redrawn on a coarser grid to keep the page small:

| Order | Silhouette | By |
|:------|:-----------|:---|
| Lepidoptera | [*Papilio glaucus*](https://www.phylopic.org/images/3cb9df90-d587-47b0-956f-43fe71a538cf) | Andy Wilson |
| Hymenoptera | [*Lasioglossum calceatum*](https://www.phylopic.org/images/1bbd9d5c-99bb-44f0-ab91-b04d523d4d34) | Ferran Sayol |
| Diptera | [*Sarcophaga carnaria*](https://www.phylopic.org/images/0a75d315-b310-4267-bd8c-5175c9ae0a0a) | Guillaume Dera |
| Coleoptera | [*Cicindela hybrida*](https://www.phylopic.org/images/f5b4eca8-b306-4dc4-9c4e-45f1305edc62) | Prespa Research Group |
| Hemiptera | [*Halyomorpha halys*](https://www.phylopic.org/images/bb330abc-f3ed-4d0e-a419-6fecf71ece1a) | Christoph Schomburg |
| Orthoptera | [*Trimerotropis maritima*](https://www.phylopic.org/images/e7ba011c-6172-47ca-84bf-0dfc87b47a32) | Andy Wilson |
| Odonata | [*Plathemis lydia*](https://www.phylopic.org/images/e46b514a-3248-4fdd-8d41-91b166643a57) | Andy Wilson |

## Inspiration

Built for the Puddling behavior project run by [@lrussoutk](https://www.inaturalist.org/people/lrussoutk) and [@willkuhn](https://www.inaturalist.org/people/willkuhn), to see at a glance how the tagging is going.
