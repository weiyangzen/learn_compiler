# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.h

Source group: `group-001208-4dbfac92d83a`
Grouped report: `Docs/researches/groups/group-001208-4dbfac92d83a_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.h`
Thin bridge header intended for inclusion by `ni_routes.c`. It exposes `extern struct ni_device_routes *const ni_device_routes_list[];` and pulls in the shared route API from `../ni_routes.h`.

Integration role is to decouple the generic routing logic from the generated board table implementation. Dependencies are minimal. Risk: the include guard name contains a typo (`ROUTINT`), harmless by itself but a maintenance smell and easy to duplicate accidentally if another header “fixes” the spelling. Study note: this header deliberately exposes only the registry, not individual boards.
