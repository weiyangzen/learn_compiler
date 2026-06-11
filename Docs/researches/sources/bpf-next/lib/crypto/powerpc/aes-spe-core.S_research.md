# Research: sources/bpf-next/lib/crypto/powerpc/aes-spe-core.S

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes-spe-core.S`
Purpose: hand-written PowerPC SPE single-block AES encrypt/decrypt round cores. Important symbols: `_GLOBAL(ppc_encrypt_block)` and `_GLOBAL(ppc_decrypt_block)` plus local macros (`LAH`, `LAL`, `LAE`, `LAD`, etc.) that synthesize table addresses and loads. Dependencies/integration: consumes register conventions from `aes-spe-regs.h`, key schedules from the modes layer, and table layout from `aes-tab-4k.S`. Risks/study notes: this is table-based AES in assembly, so constant-time properties are weaker than dedicated crypto instructions; study the calling contract comments first, since these routines assume pre-xored state and preinitialized pointers/counters.
