# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.c

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.c`
- Purpose: full Intel PT stream decoder and state machine, transforming PT packets and instruction walks into higher-level trace samples, timestamps, events, and synchronization state.
- Important symbols: `struct intel_pt_decoder` is the core mutable engine; major entry points are `intel_pt_decoder_new()`, `intel_pt_decode()`, `intel_pt_fast_forward()`, and `intel_pt_find_overlap()`. Internal subsystems cover packet walking, instruction walking, timestamp correlation (`TSC`/`TMA`/`MTC`/`CYC`/`CBR`), VM time correlation, PSB sync/resync, hop/leap fast modes, return stack handling, and overlap detection.
- Dependencies: packet decoder, instruction decoder, auxtrace buffer callbacks, VMCS lookup callback, logging, Linux helpers, and caller-supplied trace/instruction accessors in `intel_pt_params`.
- Integration role: this is the central PT decoding engine used by higher perf PT features; it abstracts raw packet parsing into `struct intel_pt_state` samples, including flags for branches, transactions, PTWRITE, power events, block items, CFE/EVD payloads, and sampled IPC/cycle information.
- Risks: very stateful and error-prone code path with many recovery states; timestamp logic is subtle and architecture-specific; VM time-correlation can rewrite trace bytes in-place; overlap heuristics depend on PSB/TSC presence and may mis-handle unusual traces; infinite-loop detection is heuristic.
- Study notes: read in layers: constructor/setup, sync (`intel_pt_sync*`), steady-state decode (`intel_pt_walk_trace`), timestamp subsystem, then overlap/fast-forward helpers. `pkt_state` transitions define most behavior.
