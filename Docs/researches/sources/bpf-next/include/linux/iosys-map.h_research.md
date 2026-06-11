# Research: sources/bpf-next/include/linux/iosys-map.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iosys-map.h`
- Purpose: abstraction over pointers that may reference normal system memory or MMIO, allowing one code path for both.
- Important symbols/config: `struct iosys_map { union ptr; bool is_iomem; }`; initializers and setters for system vs I/O memory; helpers for null/equality/clear/increment; copy/set primitives `iosys_map_memcpy_to/from`, `iosys_map_memset`; typed read/write macros `iosys_map_rd/wr` and field-access helpers.
- Dependencies/integration/risks/study notes: depends on `linux/io.h` and string ops. Integration role is especially useful in DRM/graphics-like buffer code that may back onto VRAM/MMIO or RAM. Risks: open-coding field access is discouraged, 64-bit I/O reads degrade to memcpy on !`CONFIG_64BIT`, and unaligned typed access can still be problematic despite the abstraction.
