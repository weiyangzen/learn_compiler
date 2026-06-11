# Research: sources/bpf-next/include/asm-generic/fprobe.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/fprobe.h`
- Purpose: generic 64-bit encoding scheme for compact `fprobe` header storage.
- Key symbols/config: `ARCH_DEFINE_ENCODE_FPROBE_HEADER`, `FPROBE_HEADER_MSB_*`, `arch_fprobe_header_encodable`, encode/decode macros; active only under `CONFIG_64BIT`.
- Dependencies/integration: depends on `linux/bits.h` and assumptions about high address bits of `struct fprobe *`.
- Risks/study notes: correctness relies on pointer bit-pattern assumptions (`0xf...` by default); arches with different canonical-address layouts must override.
