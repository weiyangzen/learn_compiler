# Research: sources/bpf-next/tools/perf/scripts/python/arm-cs-trace-disasm.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/arm-cs-trace-disasm.py`
- Purpose: perf-script plugin for ARM CoreSight trace output, optionally dumping disassembly and source lines around branch/instruction samples.
- Important symbols: CLI parser, `find_vmlinux`, `get_dso_file_path`, `read_disam`/`print_disam`, `print_srccode`, `process_event`.
- Dependencies: `perf_trace_context` helpers (`perf_sample_srccode`, `perf_config_get`), `objdump`/configured disassembler, build-id cache layout, CoreSight sample field conventions.
- Integration role: post-processing tool sitting on perf script’s event stream, correlating samples with binaries/source/disassembly.
- Risks: extensive reliance on environment (`PERF_BUILDID_DIR`, vmlinux availability), path heuristics, and specific sample dictionary keys; global mutable state per CPU can mis-handle unexpected sample ordering; `subprocess.check_output` failures are unhandled.
- Study notes: branch processing reconstructs instruction ranges by pairing successive packets per CPU; source and disassembly paths are intentionally decoupled.
