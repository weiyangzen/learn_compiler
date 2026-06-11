# Research: sources/bpf-next/arch/powerpc/boot/of.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/of.c`
Purpose: boot path selector and OF-specific platform setup. Key symbols: `of_try_claim()`, `of_image_hdr()`, `of_platform_init()`, `platform_init()`, `claim_base`, `PROG_START`. Dependencies: Open Firmware client interface from `of.h`, console init, allocator hooks, ePAPR fallback. Role: chooses between classic Open Firmware (`r5` present) and ePAPR, and for OF installs platform malloc/exit/vmlinux allocation/image-header hooks. Risks/study: `claim_base` uses coarse 1 MiB stepping and firmware heuristics for older platforms.
