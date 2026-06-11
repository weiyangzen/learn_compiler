# Research: sources/bpf-next/include/video/pixel_format.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/pixel_format.h`
Purpose: generic structural description of a pixel format plus comparison helpers. Important symbols are `struct pixel_format`, the predefined initializer macros (`PIXEL_FORMAT_C8`, `PIXEL_FORMAT_RGB565`, `PIXEL_FORMAT_XRGB8888`, etc.), and the inline `pixel_format_cmp()` / `pixel_format_equal()` helpers that compare semantic fields instead of raw memory. Integration role is format matching across code that wants offsets/lengths rather than FOURCCs; risks are reliance on fully initialized descriptors and the fact that comparison only captures the fields modeled here, not external semantics like endianness beyond channel offsets. Study note: the helper macros make this header more robust than hand-built literals.
