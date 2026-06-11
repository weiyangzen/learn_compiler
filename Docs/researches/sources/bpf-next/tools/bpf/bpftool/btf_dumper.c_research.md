# Research: sources/bpf-next/tools/bpf/bpftool/btf_dumper.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/btf_dumper.c`
- Purpose: runtime data dumper that interprets raw bytes according to BTF types, plus utilities for printing standalone type signatures and source line info.
- Important symbols/functions: `btf_dumper_type()` dispatches by BTF kind; handlers cover integers/bitfields, enums, enums64, structs/unions, arrays, pointers, vars, and datasecs. `dump_prog_id_as_func_ptr()` optionally renders pointer values as `prog_name/prog_id` when the pointee type resolves to a function prototype.
- Bitfield/int logic: `btf_dumper_bitfield()`, `btf_int128_shift()`, and `btf_dumper_int_bits()` manage endian-aware extraction of arbitrary-width fields and 128-bit integers.
- Signature generation: `btf_dump_func()` and `__btf_dumper_type_only()` build C-like textual type/function declarations for display helpers.
- Integration role: shared support layer for bpftool commands that need structured value printing or annotated source/line output.
- Risks/study notes: correctness is heavily endian- and layout-sensitive; only a subset of BTF kinds are renderable as runtime values, with unsupported kinds producing placeholder text or errors.
