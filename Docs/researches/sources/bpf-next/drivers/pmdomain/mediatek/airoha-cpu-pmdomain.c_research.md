# Research: sources/bpf-next/drivers/pmdomain/mediatek/airoha-cpu-pmdomain.c

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/airoha-cpu-pmdomain.c`
Purpose: exposes an Airoha CPU PM domain plus a read-only CPU clock view backed by secure monitor calls.

Important symbols/configuration: SMCCC opcodes `AIROHA_SIP_AVS_HANDLE`, `AIROHA_AVS_OP_FREQ_DYN_ADJ`, `AIROHA_AVS_OP_GET_FREQ`; `struct airoha_cpu_pmdomain_priv`; clock ops `airoha_cpu_pmdomain_clk_ops`; genpd callback `airoha_cpu_pmdomain_set_performance_state()`.

Dependencies: `arm_smccc_1_1_invoke()`, clock framework, generic PM domains, OF clock provider, compatible `"airoha,en7581-cpufreq"`.

Integration role: provides cpufreq-facing clock rate reads and lets genpd performance-state requests translate into ATF/SMC frequency changes.

Risks/study notes: `determine_rate()` is a stub returning success without changing `req`, so consumers must not expect real rate selection help. SMCCC result handling is minimal: only bit 0 of `res.a0` is checked on set-performance; richer firmware error signaling would be lost.
