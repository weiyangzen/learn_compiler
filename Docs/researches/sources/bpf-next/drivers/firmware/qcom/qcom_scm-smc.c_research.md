# Research: sources/bpf-next/drivers/firmware/qcom/qcom_scm-smc.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm-smc.c`
- Purpose: modern Qualcomm SCM transport over SMCCC SMC calls, including waitqueue and retry handling.
- Important symbols: `__scm_smc_call()`, `__scm_smc_do()`, `__scm_smc_do_quirk()`, `__scm_smc_do_quirk_handle_waitq()`, `scm_get_wq_ctx()`, `fill_wq_resume_args()`.
- Dependencies/integration: consumes `qcom_scm_desc`, `qcom_scm_convention`, `qcom_tzmem` pools for external argument buffers, and waitqueue completion helpers implemented in `qcom_scm.c`.
- Behavior: first four args are passed in registers, extras go in a TZMem buffer whose physical address is placed in the last register; non-atomic calls serialize with a mutex, handle Qualcomm A6 quirk, resume from `QCOM_SCM_WAITQ_SLEEP`, and retry `QCOM_SCM_V2_EBUSY`.
- Risks: correctness depends on exact convention (`ARM_32` vs `ARM_64`), correct endianness for ext-arg buffers, and working waitqueue interrupt plumbing; atomic calls skip mutex/waitqueue flow and cannot sleep.
- Study notes: this is the transport layer most other Qualcomm firmware features ultimately ride on.
