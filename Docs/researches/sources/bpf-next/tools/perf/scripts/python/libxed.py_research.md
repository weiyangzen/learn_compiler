# Research: sources/bpf-next/tools/perf/scripts/python/libxed.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/libxed.py`
- Purpose: thin `ctypes` wrapper around `libxed.so` for one-instruction decode/format, used by Intel PT scripts for inline disassembly.
- Important symbols/config: `xed_state_t`, `XEDInstruction` scratch buffers, and `LibXED.SetMode()` / `DisassembleOne()`; formatting is hard-coded to AT&T syntax (`xed_format_context(..., 2, ...)`) and 32-bit vs 64-bit mode is selected manually.
- Dependencies/integration: dynamically loads `libxed.so` or `/usr/local/lib/libxed.so`; exports a minimal object API consumed by `intel-pt-events.py`.
- Risks/study notes: ABI assumptions are brittle, especially the fixed 512-byte decoded-inst buffer and the hard-coded instruction length byte `inst.xedd[166]`; library load and decode failures are mostly silent.
