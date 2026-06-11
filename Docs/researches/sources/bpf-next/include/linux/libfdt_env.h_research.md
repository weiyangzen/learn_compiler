# Research: sources/bpf-next/include/linux/libfdt_env.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libfdt_env.h`
Defines the kernel environment expected by libfdt: integer limits/macros, big-endian typedefs (`fdt16_t`, `fdt32_t`, `fdt64_t`), and endian conversion helpers. It depends on kernel limits/string headers and `<asm/byteorder.h>`.

This is ABI-relevant because it fixes the data representation used by libfdt inside the kernel. Risk is mostly type/endian correctness; the conversions are straightforward wrappers over kernel byteorder helpers.
