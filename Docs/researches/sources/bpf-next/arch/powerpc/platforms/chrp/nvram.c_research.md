# Research: sources/bpf-next/arch/powerpc/platforms/chrp/nvram.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/nvram.c`
Purpose: CHRP NVRAM backend using RTAS fetch/store services and device-tree sizing.

Important symbols/configuration: global `nvram_size`, 1-byte staging buffer `nvram_buf[4]`, lock `nvram_lock`, read/write helpers bound into `ppc_md`, and `chrp_nvram_init()` which discovers `/nvram` and `#bytes`.

Dependencies: RTAS calls/tokens, OF tree, `ppc_md` machine descriptor hooks.

Integration role: installs platform NVRAM operations used by generic PPC NVRAM consumers.

Risks: single-byte RTAS transactions only; if firmware expects stronger alignment/size rules, behavior depends on RTAS. Uses `__pa(nvram_buf)` on static kernel memory, so assumptions about physical accessibility matter.

Study notes: a good example of CHRP deferring persistent storage access entirely to firmware rather than direct MMIO.
