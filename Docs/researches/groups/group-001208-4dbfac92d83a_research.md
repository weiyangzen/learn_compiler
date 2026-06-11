## `sources/bpf-next/drivers/comedi/drivers/ni_routes.h`
Defines the routing data model and lookup/validation API used by NI Comedi drivers. Core types are `struct ni_route_set` (one destination, many allowed sources), `struct ni_device_routes` (all route sets for one board), and `struct ni_route_tables` (board-specific valid routes plus family-wide register encoding table).

Important symbols:
- Assignment/lookup: `ni_assign_device_routes()`, `ni_find_route_set()`, `ni_lookup_route_register()`, `ni_find_route_source()`
- Validation/helpers: `ni_route_to_register()`, `route_is_valid()`, `route_register_is_valid()`, `ni_check_trigger_arg*()`
- Classification helpers: `channel_is_pfi()`, `channel_is_rtsi()`, `channel_is_ctr()`, `ni_is_cmd_dest()`
- Export/introspection: `ni_count_valid_routes()`, `ni_get_valid_routes()`, `ni_sort_device_routes()`

Dependencies are Linux kernel headers plus `linux/comedi.h` for NI signal macros like `NI_PFI()`, `TRIGGER_LINE()`, `NI_CtrSource()`. Integration role is as the contract between generated per-board route tables and runtime routing/trigger validation code. Risks: the API mixes abstract NI signal IDs and raw register values (`ni_get_reg_value_roffs()`), so callers must pass the right namespace; generated tables visibly use sentinel-terminated arrays while the struct also has `n_src`, so initialization/postprocessing correctness matters. Study note: BIT(6) is overloaded to mean “requires RTSI mux/intermediate path”, which is important when tracing register semantics.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.c`
Provides the runtime registry of generated per-board route tables via `ni_device_routes_list[]`, terminated by `NULL`. This is the visible board-selection table that higher-level assignment code will scan.

Dependencies are `ni_device_routes.h` and `ni_device_routes/all.h`, which supply the struct definition and the per-board externs. Integration role is simple but central: if a board is not listed here, assignment code cannot discover its route table even if a declaration exists elsewhere. Risk: this file’s list is smaller than the declarations in `all.h` (`ni_pxie_6535_device_routes`, `ni_pxie_6738_device_routes` are declared there but not listed here), which suggests generator drift or an intentionally incomplete subset. Study note: the table contains pointers, not copies, so the lifetime and immutability of the generated `struct ni_device_routes` objects matter.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.h`
Thin bridge header intended for inclusion by `ni_routes.c`. It exposes `extern struct ni_device_routes *const ni_device_routes_list[];` and pulls in the shared route API from `../ni_routes.h`.

Integration role is to decouple the generic routing logic from the generated board table implementation. Dependencies are minimal. Risk: the include guard name contains a typo (`ROUTINT`), harmless by itself but a maintenance smell and easy to duplicate accidentally if another header “fixes” the spelling. Study note: this header deliberately exposes only the registry, not individual boards.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/all.h`
Generated extern declaration hub for all per-board `struct ni_device_routes` objects. It centralizes symbol exposure so aggregation code can reference board definitions without per-file includes.

Dependencies are `../ni_device_routes.h` for the struct type. Integration role is build/link-time wiring: each declared symbol must be defined by some generated `.c` file and optionally referenced from `ni_device_routes_list[]`. Risk: visible mismatch with `ni_device_routes.c` implies possible stale declarations or missing registrations; declared-but-unlisted boards will compile yet remain unreachable. Study note: this file is a good completeness checklist when auditing supported board coverage.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6070e.c`
Generated route table for legacy `pci-6070e`. It defines `ni_pci_6070e_device_routes` with `.device = "pci-6070e"` and a compound-literal array of `struct ni_route_set` entries plus sentinel terminators.

Routing profile is relatively narrow and older-style:
- `PFI0..PFI9` mostly export one internal signal each.
- `TRIGGER_LINE(0..6)` accept a shared set of AI/AO/counter outputs; `TRIGGER_LINE(7)` is fixed to `NI_20MHzTimebase`.
- Counter source/gate destinations accept PFI, trigger lines, timebases, and a few internal events.
- AI/AO clocks and triggers can be sourced from PFIs, trigger lines, some counter outputs, and select timebases.
- `NI_MasterTimebase` can come from `TRIGGER_LINE(7)` or `NI_20MHzTimebase`.

Dependencies are the NI signal macros from `ni_routes.h`/`comedi.h`. Integration role is to define board-specific validity on top of a family register-value table handled elsewhere. Risks: table semantics rely on `0` as an in-band terminator for both source lists and route-set list; `n_route_sets`/`n_src` are not initialized here, so later preprocessing must populate or ignore them correctly. Study note: compared with M-series files below, this board lacks many AO/DI/DO/counter auxiliary destinations and is a good baseline for older hardware capability.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6220.c`
Generated route table for `pci-6220`. This board has much broader routing than `pci-6070e`, especially across `PFI0..PFI15`, `TRIGGER_LINE(0..7)`, counters, and digital clocks.

Important visible features:
- Every `PFI0..PFI15` can output a common broad set of internal events, including counter signals, AI clocks/triggers, DI/DO clocks, `NI_FrequencyOutput`, and `NI_ChangeDetectionEvent`.
- `TRIGGER_LINE(0..7)` accept `PFI0..PFI5` plus many internal events including `NI_10MHzRefClock`.
- Counter subsystem is richer: `NI_CtrSource`, `NI_CtrGate`, `NI_CtrAux`, `NI_CtrA`, `NI_CtrB`, `NI_CtrZ`, `NI_CtrArmStartTrigger`.
- AI timing destinations support PFIs, trigger lines, counter outputs, and timebases (`20MHz`, `80MHz`, `100kHz`).
- DI/DO sample clocks can be driven from internal clocks/events, including AI clocks.

Integration role is a board capability matrix consumed by generic route validation. Risks: asymmetry is easy to miss; for example trigger lines only list `PFI0..PFI5` as visible sources while counter/AI destinations accept all `PFI0..PFI15`. Study note: this file shows the M-series pattern without AO-specific routes.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6221.c`
Generated route table for `pci-6221`, structurally very similar to `pci-6220` but with analog-output routing added. It defines `ni_pci_6221_device_routes`.

Key deltas from `pci-6220` visible in the source:
- `PFI0..PFI15` destination lists include `NI_AO_SampleClock` and `NI_AO_StartTrigger`.
- `TRIGGER_LINE(0..7)` accept `NI_AO_SampleClock`, `NI_AO_StartTrigger`, and `NI_AO_PauseTrigger`.
- AO destinations appear: `NI_AO_SampleClock`, `NI_AO_SampleClockTimebase`, `NI_AO_StartTrigger`, `NI_AO_PauseTrigger`.
- DI/DO sample clocks can take `NI_AO_SampleClock` as a source.

Integration role is to distinguish the AO-capable sibling board from `pci-6220`. Risks: the file is largely repetitive, so generator correctness matters more than manual review; a single missing AO source in one repeated block would be hard to spot. Study note: compare this with `pci-6220` to isolate which routes are tied to AO capability rather than the base M-series routing fabric.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6229.c`
Generated route table for `pci-6229`. In the visible subset it is effectively the same routing shape as `pci-6221`: broad PFI/trigger/counter connectivity plus full AO, DI, and DO clock routing.

Important symbols/configuration mirror `pci-6221`:
- `PFI0..PFI15` export AI/AO/counter/digital/internal events.
- `TRIGGER_LINE(0..7)` accept PFI, AI, AO, counter, `NI_10MHzRefClock`, `NI_FrequencyOutput`, `NI_ChangeDetectionEvent`.
- Full counter auxiliary/quadrature-related destinations are present.
- AI/AO timing destinations accept internal outputs and timebases.

Integration role is another board-specific capability map under the same generic routing engine. Risk: because this file is nearly identical to `pci-6221`, support differences likely live in register-encoding tables or unseen consumers; reviewers should not assume identical hardware just from this route list alone. Study note: good candidate for diff-based auditing against `pci-6221` to find the few meaningful board distinctions, if any.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6251.c`
Generated route table for `pci-6251`. It follows the richer M-series/AO-capable pattern and adds visible support for `NI_AnalogComparisonEvent` across many destinations.

Notable configuration:
- `PFI0..PFI15`, trigger lines, counter sources/gates/aux/A/B/Z/arm-start, AI, AO, DI, and DO are all represented.
- `NI_AnalogComparisonEvent` is routable broadly: to PFIs, trigger lines, counter destinations, AI/AO clocks/triggers, and DI/DO clocks.
- `TRIGGER_LINE(0..7)` accept AO and AI pause/start/sample signals plus analog comparison.
- Timebase destinations use `NI_20MHzTimebase` and `NI_100kHzTimebase`; counters additionally use `NI_80MHzTimebase`.

Integration role is to encode the board’s expanded event fabric for validation and register lookup. Risk: analog-comparison support is pervasive but not universal in earlier boards, so using shared higher-level logic across 62xx/625x devices must stay table-driven. Study note: this is the first visible file where `NI_AnalogComparisonEvent` clearly becomes a first-class routing source.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6254.c`
Generated route table for `pci-6254`. Its visible pattern matches `pci-6251` in breadth and analog-comparison support, but AO destinations are absent in this file.

Key observations:
- `PFI0..PFI15` can output AI/counter/digital/frequency/change-detect/analog-comparison events.
- Trigger lines accept PFI, AI, counter, `NI_10MHzRefClock`, frequency, change-detect, analog-comparison.
- Counter destinations include source/gate/aux/A/B/Z/arm-start and allow analog-comparison.
- AI and digital sample-clock destinations are present; AO-specific route sets are not visible.

Integration role is to model a 625x variant without AO route endpoints in this subset. Risk: the similarity to `pci-6251` can hide the meaningful omission of AO routes; code that assumes “625x implies AO routing” would be wrong. Study note: use this file to separate “625x family” behavior from “AO-capable 625x board” behavior.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6259.c`
Generated route table for `pci-6259`. This is the AO-capable analogue to `pci-6254`, with the same broad analog-comparison integration plus explicit AO destinations.

Visible characteristics:
- PFI destinations expose AI, AO, counter, digital, frequency, change-detect, and analog-comparison sources.
- Trigger lines accept AI/AO pause/start/sample signals, counter signals, `NI_10MHzRefClock`, frequency, change-detect, analog-comparison.
- Counter destinations remain fully populated.
- AI/AO sample-clock timebases and start/pause triggers are all routeable; DI/DO sample clocks can source AO signals too.

Integration role is another rich board capability matrix under the common NI routing API. Risk: this file and `pci-6251` are very similar, so board differentiation may depend on unseen metadata beyond routing. Study note: compare with `pci-6254` to isolate the AO additions inside the 625x family.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6534.c`
Generated route table for `pci-6534`, much smaller and clearly specialized. It defines PFI/RTSI-style connectivity only, with no AI/AO/counter/digital-clock destinations visible beyond `NI_MasterTimebase`.

Important configuration:
- `PFI0..PFI7` can output only `TRIGGER_LINE(0..6)`.
- `TRIGGER_LINE(0..6)` can source from `PFI0..PFI6` and the other trigger lines, but not themselves.
- `TRIGGER_LINE(7)` is fixed to `NI_20MHzTimebase`.
- `NI_MasterTimebase` can be driven by `TRIGGER_LINE(7)` or `NI_20MHzTimebase`.

Integration role is a minimal routing table for a digital I/O board with a much simpler signal fabric. Risks: there is no `PFI7` as a source in trigger-line lists, despite `PFI7` existing as a destination; whether that is intentional hardware asymmetry or generator artifact must be treated as table truth unless verified elsewhere. Study note: this is the clearest example that NI routing support is highly board-specific and not just a superset/subset progression.
