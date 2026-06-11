# Research: sources/bpf-next/drivers/video/fbdev/cg3.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/cg3.c`
- SBus/OpenFirmware fbdev driver for Sun CG3/cgRDI hardware: programs legacy timing registers when firmware does not provide geometry, manages the Brooktree DAC palette, and supports blanking plus mmap/ioctl via sbus helpers.
- Important pieces: `cg3_setcolreg()` with the packed software shadow colormap `sw_cmap`, `cg3_blank()`, `cg3_rdi_maybe_fixup_var()` parsing OF `params`, default mode tables `cg3regvals_*`, and `cg3_do_default_mode()`. Dependencies are OF, SBus mappings, and Brooktree-style DAC register access.
- Risks/study notes: palette loading logic is intentionally unusual because hardware consumes 4-color chunks; RDI geometry parsing is string-based and fragile; acceleration is absent and default-mode programming is tightly bound to legacy monitor IDs.
