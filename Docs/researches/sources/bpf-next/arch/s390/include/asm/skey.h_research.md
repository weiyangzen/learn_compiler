# Research: sources/bpf-next/arch/s390/include/asm/skey.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/skey.h`
Declares storage-key region metadata, linker-section emission via `SKEY_REGION`, and lazy initialization through `skey_regions_initialize()`. It depends on `asm/rwonce.h`; the main risk is section-based metadata correctness, since the runtime only gates initialization on a once-read flag.
