# Research: sources/bpf-next/tools/objtool/arch/x86/orc.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/x86/orc.c`
- Purpose: Converts x86 `cfi_state` into ORC unwind table entries, handles endianness for serialized offsets, and formats dump output.
- Important symbols: `init_orc_entry()`, `write_orc_entry()`, `orc_print_dump()`.
- Dependencies: x86 ORC register enums from `asm/orc_types.h`, `bswap_if_needed()`, generic ELF relocation helpers.
- Integration role: Backend encoder for `orc_create()`, translating many possible CFA bases including indirect-SP/BP modes used by stack swizzles and DRAP.
- Risks: Unsupported CFA/BP base combinations are fatal. Byte-swapping is handled on write and dump paths, so inconsistent endianness handling elsewhere would be hard to spot.
- Study notes: Unlike LoongArch, x86 ORC only serializes SP/BP state here; return-address recovery is implicit in unwind rules.
