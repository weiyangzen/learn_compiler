# Research: sources/bpf-next/drivers/crypto/ccp/ccp-dev-v5.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-dev-v5.c`
Purpose: hardware-specific implementation for CCP v5 command descriptors, LSB allocation, queue setup, and interrupts. Important symbols: LSB allocator/free, `union ccp_function`, descriptor field macros, `ccp5_do_cmd()`, per-engine `ccp5_perform_*`, LSB assignment helpers, `ccp5_init()/destroy()`, `ccpv5a`/`ccpv5b`. Dependencies: coherent queue memory, descriptor layout in `ccp-dev.h`, SP IRQ helpers, RNG/DMAengine/debugfs registration. Integration role: fills 8-dword descriptors in host queue memory, updates queue tail register, assigns per-queue/private/shared LSB regions, and exposes device variants with different setup hooks. Risks/study notes: LSB assignment is complex and central to correctness; BIOS-broken device detection treats `0xffffffff` queue mask as non-fatal init refusal; `ccp5other_config()` hard-codes several device registers.
