# Research: sources/bpf-next/scripts/bpf_doc.py

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/bpf_doc.py`
- Purpose: parses `include/uapi/linux/bpf.h` comments and enums/macros to generate helper/syscall documentation in RST/JSON or a helper-declaration header for BPF C programs.
- Important symbols: `HeaderParser` extracts syscall docs, helper docs, enum positions/IDs, and validates ordering/grouping; printer classes render helpers/syscalls as RST, JSON, or a C header; `Helper.proto_break_down()` normalizes prototypes for structured output.
- Dependencies/integration: uses regex-heavy parsing of BPF header comment conventions, `git`/`make kernelversion` for version metadata, and command-line switches `--header` / `--json`. Output targets are keyed by `printers`.
- Risks/study notes: parser is format-sensitive and will fail hard on comment layout drift. It deliberately checks that helper comment order matches `enum bpf_func_id` position and that every documented helper maps to `___BPF_FUNC_MAPPER`, making it both generator and consistency checker.
