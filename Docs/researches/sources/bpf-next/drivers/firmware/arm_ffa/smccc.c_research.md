# Research: sources/bpf-next/drivers/firmware/arm_ffa/smccc.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/smccc.c`
- Purpose: SMCCC-based FF-A transport backend selector.
- Important symbols/config: `__arm_ffa_fn_smc`, `__arm_ffa_fn_hvc`, `ffa_transport_init`; chooses SMC vs HVC based on `arm_smccc_1_1_get_conduit()`.
- Dependencies/integration: provides the `invoke_ffa_fn` callback consumed by `driver.c`; requires SMCCC v1.2 or later.
- Risks: no fallback beyond `-EOPNOTSUPP`; conduit detection is authoritative, so platform firmware misreporting blocks FF-A entirely.
- Study notes: intentionally minimal; all protocol semantics stay in `driver.c`, this file only abstracts the calling convention.
