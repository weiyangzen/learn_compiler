# Research: sources/bpf-next/tools/objtool/include/objtool/endianness.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/endianness.h`
- Purpose: endian-conversion helpers for reading/writing target-native ELF data on possibly different-endian hosts.
- Important symbols: `need_bswap()` and `__bswap_if_needed(ehdr, val)`.
- Dependencies: `linux/kernel.h`, system `<endian.h>`, `GElf_Ehdr`.
- Integration role: used by ELF accessors such as `annotype()` to interpret raw section payloads correctly.
- Risks/study notes: macro only supports 2/4/8-byte values; anything else triggers `BUILD_BUG()`.
