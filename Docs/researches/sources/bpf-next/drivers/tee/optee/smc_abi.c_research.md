# Research: sources/bpf-next/drivers/tee/optee/smc_abi.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/smc_abi.c`
- Purpose/integration: Full SMC transport backend for OP-TEE; implements param marshaling, SHM registration, RPC processing, secure-call scheduling, async IRQ handling, firmware-load fallback, and platform-driver probe/remove.
- Key symbols/risks/study notes: `optee_smc_do_call_with_arg()` is the core RPC loop; `optee_{enable,disable}_shm_cache()` manage secure-world SHM caching; `optee_fill_pages_list()` builds noncontiguous TMEM lists; probe negotiates capabilities to choose dynamic vs reserved SHM and async-notif mode. High-risk areas are cache cleanup across kexec, callback/RPC resume state, per-CPU IRQ setup, and mixed registered/unregistered SHM argument handling.
