# Research: sources/bpf-next/include/linux/mtd/cfi_endian.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mtd/cfi_endian.h`
- Endianness adaptation macros for CFI flash access.
- Important symbols: `CFI_HOST_ENDIAN`, `CFI_LITTLE_ENDIAN`, `CFI_BIG_ENDIAN`, `CFI_DEFAULT_ENDIAN`, and conversion macros `cpu_to_cfi{16,32,64}` / `cfi{16,32,64}_to_cpu`.
- Integration role: `cfi.h` and map drivers use this to interpret query words and command values correctly across swapped/non-native buses.
- Risks/study notes: config selection is strict; advanced CFI options require exactly one swap mode or emit a preprocessor error. All correctness here is macro-driven, so misuse is compile-time invisible.
