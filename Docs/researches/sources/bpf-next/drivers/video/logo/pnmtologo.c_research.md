# Research: sources/bpf-next/drivers/video/logo/pnmtologo.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/logo/pnmtologo.c`
- Purpose: host-side converter from ASCII PNM images to kernel `struct linux_logo` C source.
- Important symbols/config: supported logo types `mono`, `vga16`, `clut224`, `gray256`; VGA16 palette table `clut_vga16`; parsing helpers `get_number()`, `read_image()`; output paths `write_logo_*()`.
- Dependencies: standard C library only; invoked by the kernel build as `hostprogs`.
- Integration role: enforces image constraints at build time and emits generated `*_data` arrays and optional CLUT arrays with `__initconst`.
- Risks: only ASCII PNM (`P1/P2/P3`) is supported; binary PNM is rejected; `get_number()` contains PBM-specific tolerance for missing whitespace; errors terminate the process via `die()`.
- Study notes: `write_logo_clut224()` dynamically builds the palette capped at 224 colors and stores pixel indices offset by 32; `write_logo_vga16()` packs two 4-bit pixels per byte.
