# Research: sources/bpf-next/tools/perf/scripts/python/intel-pt-events.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/intel-pt-events.py`
- Purpose: `perf script` handler for Intel PT branch/instruction/source traces plus PTWRITE, power, PSB, event, and IFLAG packets; it selects `itrace` mode in `trace_begin()` and formats decoded samples in `process_event()`.
- Important symbols/config: heavy global state (`glb_args`, `glb_insn`, `glb_src`, `glb_disassembler`, `glb_switch_str`, `glb_stash_dict`) drives output mode, deferred context-switch display, and CPU/time interleaving; raw packet printers decode fixed layouts with `struct.unpack_from`.
- Dependencies/integration: imports perf Python helpers from `PERF_EXEC_PATH`, optional `LibXED` disassembly via `libxed.py`, and perf callbacks such as `perf_sample_insn()` / `perf_sample_srccode()`; `context_switch()` and `auxtrace_error()` are part of the perf script callback surface.
- Risks/study notes: broad `except:` paths hide setup/decode failures; output logic is stateful and cross-event; `print_evt()` appears to unpack EVD entries from the same buffer offset repeatedly instead of advancing `pos`; interleaving buffers all formatted output in memory before flushing.
