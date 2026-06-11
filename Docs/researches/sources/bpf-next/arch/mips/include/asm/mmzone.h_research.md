# Research: sources/bpf-next/arch/mips/include/asm/mmzone.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/mmzone.h`
Purpose: minimal MIPS NUMA memory-zone glue.

Important symbols/configuration:
- Includes `<mmzone.h>` only under `CONFIG_NUMA`.
- Provides fallback macros `pa_to_nid(addr)` and `nid_to_addrbase(nid)` returning `0` if not defined elsewhere.

Dependencies:
- Depends on `asm/page.h`; optional dependency on generic NUMA mmzone definitions.

Integration role:
- Lets generic memory code compile on both NUMA and non-NUMA MIPS setups without requiring every platform to provide topology helpers.

Risks:
- The default `0` mappings are safe only for non-NUMA/simple setups; platform code must override them where topology matters.

Study notes:
- This is a compatibility shim, not a policy file.
