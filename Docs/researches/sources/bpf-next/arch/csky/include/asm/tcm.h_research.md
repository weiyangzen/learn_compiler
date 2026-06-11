# Research: sources/bpf-next/arch/csky/include/asm/tcm.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/tcm.h`
Exposes tightly-coupled memory annotations (`__tcmdata`, `__tcmconst`, `__tcmfunc`, `__tcmlocalfunc`) plus alloc/free APIs. It depends on `CONFIG_HAVE_TCM` and is matched by linker script sections and `mm/tcm.c`. Risk is hard build failure if included without TCM support, which is intentional.
