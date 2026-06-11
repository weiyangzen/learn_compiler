## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6602.c`
- Purpose: generated board-specific routing matrix for `ni_pci_6602_device_routes`, identifying valid source-to-destination connections for device string `"pci-6602"`.
- Important symbols/configuration: very large use of `NI_PFI(0..39)`, `TRIGGER_LINE(0..7)`, `NI_CtrSource/Gate/InternalOutput/Aux/ArmStartTrigger(0..7)`, fixed timebases (`NI_20MHzTimebase`, `NI_80MHzTimebase`, `NI_100kHzTimebase`), `NI_MasterTimebase`, and `NI_LogicLow/High`. Lists are `0`-terminated, and the whole route-set array is terminated by `{ .dest = 0 }`.
- Dependencies/integration: depends on `../ni_device_routes.h` for route-table types and on `all.h` for route-ID macros; integrates as pure static data consumed by NI routing code for this board.
- Study notes: this is an 8-counter, counter-centric table. Some PFIs are hardwired outputs for timebases or specific counter gate/source signals, while many higher PFIs and all trigger lines expose broad cross-routing among PFIs, trigger lines, counters, and logic constants. `NI_MasterTimebase` can come from `TRIGGER_LINE(7)` or `NI_20MHzTimebase`.
- Risks: the file is tool-generated and enormous; manual edits are error-prone. Correctness depends on sentinel termination and on subtle asymmetries in repeated lists, so diffs should be reviewed mechanically rather than by spot reading.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6713.c`
- Purpose: generated route table for `"pci-6713"`, focused on a small counter + analog-output topology.
- Important symbols/configuration: `ni_pci_6713_device_routes`; PFIs `3/4/8/9` expose counter source/gate signals, `PFI(5)` exposes `NI_AO_SampleClock`, `PFI(6)` exposes `NI_AO_StartTrigger`, `TRIGGER_LINE(7)` is fixed to `NI_20MHzTimebase`.
- Dependencies/integration: same static-data pattern via `ni_device_routes.h` and `all.h`; this file contributes one board descriptor to the routing metadata set.
- Study notes: `TRIGGER_LINE(0..6)` can be driven by counter0 source/gate/internal output/output and AO timing signals. `NI_CtrSource(0/1)` accept PFIs, trigger lines, `NI_MasterTimebase`, `NI_20MHzTimebase`, and `NI_100kHzTimebase`. `NI_CtrGate(0/1)` accept PFIs, trigger lines, and the opposite counter’s internal output. AO timing is configurable via PFIs, trigger lines, counter internal output, and `NI_AO_SampleClockTimebase`.
- Risks: compact but still repetitive; the gate/output asymmetry between counter 0 and 1 is easy to miss. `TRIGGER_LINE(7)` is special-cased as timebase-only.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6723.c`
- Purpose: generated route table for `"pci-6723"`.
- Important symbols/configuration: exported object is `ni_pci_6723_device_routes`; visible route contents match the `pci-6713` file exactly, including the same PFIs, trigger lines, counter routes, and AO timing routes.
- Dependencies/integration: same include pair and same integration pattern as other files in this directory.
- Study notes: this visible duplication suggests the routing model is shared across these two devices, at least for the signals exposed here. AO timing, counter routing, and trigger-line fanout are identical in the provided code.
- Risks: because this is generated duplicated data, divergence bugs can happen if tooling changes one device definition but not the other. Reviewers should compare generated outputs rather than assume duplication is intentional forever.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pci-6733.c`
- Purpose: generated route table for `"pci-6733"`, again centered on counters + AO but with extra digital sample-clock outputs.
- Important symbols/configuration: same core symbols as `pci-6713/6723`, plus `NI_DI_SampleClock` and `NI_DO_SampleClock` as destinations. `TRIGGER_LINE(7)` remains fixed to `NI_20MHzTimebase`.
- Dependencies/integration: static routing metadata only; depends on the shared route-ID/type headers.
- Study notes: the counter/AO topology is effectively the same as the other 67xx PCI files, but it additionally allows `NI_DI_SampleClock` and `NI_DO_SampleClock` to be sourced from `TRIGGER_LINE(0..6)` or `NI_AO_SampleClock`. That makes AO timing a bridge into digital timing.
- Risks: the digital-clock additions are small and easy to overlook in diffs. The route file still relies on list termination discipline and generated consistency.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxi-6030e.c`
- Purpose: generated route table for `"pxi-6030e"`, covering mixed AI, AO, and counter routing.
- Important symbols/configuration: fixed PFI outputs expose `NI_AI_StartTrigger`, `NI_AI_ReferenceTrigger`, `NI_AI_ConvertClock`, `NI_AI_SampleClock`, `NI_AO_SampleClock`, `NI_AO_StartTrigger`, and counter source/gate outputs. Trigger lines `0..5` carry mixed AI/AO/counter events; `TRIGGER_LINE(7)` is `NI_20MHzTimebase`.
- Dependencies/integration: standard `ni_device_routes.h` + `all.h`; integrates as one static descriptor.
- Study notes: this file exposes more acquisition-specific plumbing than the 67xx files. Counter sources/gates can use PFIs, trigger lines, timebases, and `NI_AnalogComparisonEvent`. AI routes include sample/start/reference/convert/pause plus `NI_AI_HoldComplete <- NI_AI_HoldCompleteEvent`. `NI_AI_ConvertClockTimebase` can come from `TRIGGER_LINE(7)`, `NI_AI_SampleClockTimebase`, `NI_MasterTimebase`, or `NI_20MHzTimebase`.
- Risks: trigger-line coverage is nonuniform (`0..5` and `7` only in visible routes). AI timing relationships are encoded as plain lists, so semantic coupling is easy to lose during maintenance.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxi-6224.c`
- Purpose: generated route table for `"pxi-6224"`, a broad M-series style routing matrix without visible AO routes.
- Important symbols/configuration: all `NI_PFI(0..15)` can emit many internal events including counters, AI timing, digital sample clocks, `NI_FrequencyOutput`, `NI_ChangeDetectionEvent`, and `NI_AnalogComparisonEvent`. Trigger lines `0..7` accept a reduced set from low-numbered PFIs plus internal events and `NI_10MHzRefClock`.
- Dependencies/integration: pure static data via the shared NI routing headers/macros.
- Study notes: counter routing is rich: `NI_CtrSource`, `NI_CtrGate`, `NI_CtrAux`, `NI_CtrA/B/Z`, and `NI_CtrArmStartTrigger` are all present. `NI_CtrSource` can use `PXI_Clk10`, `NI_20MHzTimebase`, `NI_80MHzTimebase`, `NI_100kHzTimebase`, and `NI_AnalogComparisonEvent`. AI timing routes cover sample clock/timebase, start/reference/convert/pause; DI/DO sample clocks can be fed by counter, AI, frequency, change-detection, or analog-comparison events.
- Risks: the visible matrix is extremely repetitive, which hides meaningful differences such as `NI_CtrSource(1)` accepting `NI_CtrGate(0)` and `NI_AI_ConvertClockTimebase` being restricted to `NI_AI_SampleClockTimebase` or `NI_20MHzTimebase`.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxi-6225.c`
- Purpose: generated route table for `"pxi-6225"`, extending the 6224-style matrix with analog-output routing.
- Important symbols/configuration: same broad PFI and trigger-line fanout as `pxi-6224`, but PFI and trigger routes additionally include `NI_AO_SampleClock` and `NI_AO_StartTrigger`; dedicated AO destinations include `NI_AO_SampleClock`, `NI_AO_SampleClockTimebase`, `NI_AO_StartTrigger`, and `NI_AO_PauseTrigger`.
- Dependencies/integration: identical static-data integration model.
- Study notes: this file is essentially the mixed AI/AO variant of the 6224 table. AO timing can be driven from PFIs, trigger lines, counter internal outputs, its own AO timebase, and `NI_AnalogComparisonEvent`. DI/DO sample clocks can use both AI and AO timing signals, making them cross-domain consumers.
- Risks: most lists differ from `pxi-6224` only by a few AO additions; that kind of near-duplication is fragile if generation tooling or source definitions drift.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxi-6251.c`
- Purpose: generated route table for `"pxi-6251"`, another mixed-signal PXI device with explicit `PXI_Star` involvement.
- Important symbols/configuration: PFIs can emit `PXI_Star` in addition to the usual counter/AI/AO/digital events. `PXI_Star` is also a destination, sourced by counter0 and AO timing signals. Counter, AI, AO, and digital routes frequently list `PXI_Star` as a valid source.
- Dependencies/integration: same shared headers; static route descriptor only.
- Study notes: compared with `pxi-6225`, the distinctive feature is star-trigger support. `NI_CtrSource(0/1)` accept `PXI_Star` and `PXI_Clk10`; AI/AO sample clock timebases also accept `PXI_Star`. `NI_CtrGate`, `NI_CtrAux`, `NI_CtrA/B/Z`, and `NI_CtrArmStartTrigger` include star-trigger participation in several places.
- Risks: directionality is subtle because `PXI_Star` appears as both destination and source. This is another generated near-duplicate family where a small omission can materially change synchronization capabilities.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxi-6733.c`
- Purpose: generated route table for `"pxi-6733"`, the PXI variant of the AO/counter-focused 6733 routing.
- Important symbols/configuration: shares the PCI 6733 core routes, but adds `PXI_Star` as both a source and a destination. Trigger-line coverage is narrower than the M-series files: routes are defined for lines `0..5` and `7`.
- Dependencies/integration: same data-only integration path.
- Study notes: `PXI_Star` can be driven by counter0 and AO timing signals, and can in turn feed counter sources/gates, AO clocks, AO triggers, and DI/DO sample clocks. `NI_MasterTimebase` remains selectable from `TRIGGER_LINE(7)` or `NI_20MHzTimebase`.
- Risks: easy to confuse with the PCI variant; the important difference is the presence of `PXI_Star` and the reduced trigger-line surface.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxie-6251.c`
- Purpose: generated route table for `"pxie-6251"`, a PXIe mixed-signal matrix similar in scope to the 6251 family.
- Important symbols/configuration: PFIs expose a very broad set of counter, AI, AO, DI/DO, frequency, change-detection, and analog-comparison outputs. Unlike `pxi-6251`, visible lists do not use `PXI_Star`; PFIs and trigger lines instead include both `NI_CtrGate(0)` and `NI_CtrGate(1)` as routable signals.
- Dependencies/integration: standard static route-table dependency pair.
- Study notes: trigger lines `0..7` can also carry `NI_AI_PauseTrigger` and `NI_AO_PauseTrigger`, which is broader than several other boards here. `NI_CtrSource(0)` can use `NI_CtrGate(1)` and vice versa. AI/AO timing and DI/DO clocks follow the same high-connectivity pattern as other 62xx/625x boards, but with PXIe-visible differences encoded only by allowed signal lists.
- Risks: the family resemblance to `pxi-6251` makes false assumptions likely; the absence of `PXI_Star` and presence of both counter gates in many lists are the notable visible distinctions.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxie-6535.c`
- Purpose: generated route table for `"pxie-6535"`, focused on digital input/output triggers, status events, and sample clocks rather than counter/AI/AO timing.
- Important symbols/configuration: PFIs `0..5`, `TRIGGER_LINE(0..7)`, DI/DO trigger/status signals (`NI_DI_StartTrigger`, `NI_DI_ReferenceTrigger`, `NI_DI_InputBufferFull`, `NI_DI_ReadyForStartEvent`, `NI_DI_ReadyForTransferEventBurst/Pipelined`, `NI_DO_StartTrigger`, `NI_DO_OutputBufferFull`, `NI_DO_DataActiveEvent`, `NI_DO_ReadyForStartEvent`, `NI_DO_ReadyForTransferEvent`), and `NI_ChangeDetectionEvent`.
- Dependencies/integration: same static descriptor pattern; no executable logic.
- Study notes: this table is highly asymmetric. `NI_DI_SampleClock` can only come from `NI_PFI(5)` or `TRIGGER_LINE(7)`, while `NI_DO_SampleClock` can only come from `NI_PFI(4)` or `TRIGGER_LINE(7)`. DI/DO start/reference/pause triggers are otherwise sourced from PFIs and trigger lines. PFIs themselves can mirror many DI/DO status events out to pins.
- Risks: because there are no generic timebase symbols here, consumers must not assume the trigger-line semantics of the analog/counter boards. The dedicated clock-pin asymmetry (`PFI(4)` vs `PFI(5)`) is an easy detail to miss.
