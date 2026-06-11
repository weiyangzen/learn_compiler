# Research: sources/bpf-next/drivers/tee/amdtee/Kconfig

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/Kconfig`
- Purpose: Kconfig entry for AMD’s TEE driver.
- Important symbols/config: `CONFIG_AMDTEE` defaults to module, depends on `CRYPTO_DEV_SP_PSP` and `CRYPTO_DEV_CCP_DD`.
- Dependencies: AMD PSP/CCP stack.
- Integration role: ensures the driver only builds when the platform secure processor support is present.
- Risks: backend is unusable without PSP command support.
- Study notes: dependency on PSP is reinforced throughout the implementation via `psp_tee_process_cmd()` and physical-address helpers.
