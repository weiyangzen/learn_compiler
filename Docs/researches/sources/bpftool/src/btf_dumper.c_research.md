# Research: sources/bpftool/src/btf_dumper.c

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/src/btf_dumper.c`
- Purpose: pretty-printer for concrete data values according to BTF type metadata, plus helpers for emitting function signatures and source line info.
- Important symbols/functions: `btf_dumper_type`, `btf_dumper_do_type`, handlers for ints/enums/enum64/arrays/structs/vars/datasecs/pointers, `dump_prog_id_as_func_ptr`, `btf_dumper_type_only`, `btf_dump_linfo_plain/json/dotlabel`, `btf_dump_func`.
- Dependencies: libbpf BTF/BPF APIs, JSON writer, endian macros from `<asm/byteorder.h>`, bit helpers from `<linux/bitops.h>`, `main.h`. It also assumes a `struct btf_dumper` definition from elsewhere.
- Integration role: shared rendering layer for bpftool commands that need to show typed map contents, function-pointer-as-prog-ID decoding, or annotated source/graph output.
- Risks: bitfield/int128 handling is subtle and endian-dependent. Pointer dumping treats 32-bit values as potential BPF program IDs when `prog_id_as_func_ptr` is enabled, which is powerful but heuristic. Arrays are auto-rendered as strings only for narrow cases detected by `is_str_array`.
- Study notes: this file is value-oriented, unlike `btf.c`’s type-oriented dump. The line-info helpers also feed DOT graph labels and JSON/plain disassembly annotations.
