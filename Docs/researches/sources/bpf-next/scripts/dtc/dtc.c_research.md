# Research: sources/bpf-next/scripts/dtc/dtc.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/dtc.c`
- Purpose: CLI frontend for dtc, handling format selection, option parsing, validation/fixup pipeline, and final output emission.
- Important symbols/config: global knobs `quiet`, `reservenum`, `minsize`, `padsize`, `alignsize`, `phandle_format`, `generate_symbols`, `generate_fixups`, `auto_label_aliases`, `annotate`; `guess_input_format()` and `guess_type_by_name()` infer formats from path/content.
- Dependencies/integration: dispatches to `dt_from_source/fs/blob`, `process_checks()`, label/fixup generation helpers, sort, then `dt_to_source/yaml/blob/asm`; dependency-file support writes to global `depfile`.
- Risks: many behaviors are mutually constrained (`-p` vs `-S`, `--annotate` only with `-I dts -O dts`); global state means dtc is not structured as a reusable library entrypoint.
- Study notes: plugins (`DTSF_PLUGIN`) automatically enable fixup generation; `fill_fullpaths()` computes `fullpath` and `basenamelen` before checks/output.
