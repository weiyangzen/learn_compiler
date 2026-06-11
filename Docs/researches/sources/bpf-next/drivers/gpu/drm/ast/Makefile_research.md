# Research: sources/bpf-next/drivers/gpu/drm/ast/Makefile

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/Makefile`
- Purpose: build manifest for the AST PCI DRM driver.
- Important symbols/config: aggregates generation-specific bring-up files (`ast_2000.o` ... `ast_2600.o`) plus cursor, DDC, DP, mode, memory, VBIOS, and output helpers.
- Dependencies/integration: the object list makes clear this driver is split by silicon generation for POST/init and by functional block for runtime KMS.
- Risks/study notes: generation code is separate but shares many cross-file helpers declared in `ast_drv.h`, so behavior depends on correct dispatch in `ast_drv.c`.
