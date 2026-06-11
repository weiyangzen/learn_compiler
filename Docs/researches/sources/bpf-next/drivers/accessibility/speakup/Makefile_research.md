# Research: sources/bpf-next/drivers/accessibility/speakup/Makefile

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/Makefile`
- Build graph for Speakup core plus per-synth frontends.
- `speakup.o` is a composite object assembled from many `.o` files, with `serialio.o` included only when `CONFIG_SPEAKUP_SERIALIO` is true. Separate `obj-*` lines build backend modules like `speakup_soft.o` or `speakup_dummy.o`.
- This file also defines host-side code generation: `makemapdata` produces `mapdata.h`, `genmap` converts `speakupmap.map` into `speakupmap.h`, and `main.o` depends on the generated map. Risks are build fragility around generated headers and host-tool portability.
