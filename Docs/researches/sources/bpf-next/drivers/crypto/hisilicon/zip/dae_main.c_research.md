# Research: sources/bpf-next/drivers/crypto/hisilicon/zip/dae_main.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/zip/dae_main.c`
Purpose: support code for the ZIP-associated DAE block: memory init, UACCE algorithm exposure, and DAE-specific hardware error handling and OOO/AXI control.

Important symbols/configuration: `dae_is_support()` gates everything on `QM_SUPPORT_DAE`; `hisi_dae_set_user_domain()` initializes DAE memory; `hisi_dae_set_alg()` appends DAE algorithm names to the UACCE-visible string; `hisi_dae_hw_error_enable()/disable()` and `hisi_dae_get_err_result()` integrate DAE faults into the common reset flow.

Dependencies: MMIO, `struct hisi_qm`, UACCE-visible algorithm string storage, and error-recovery enums shared with the QM framework.

Integration role: `zip_main.c` delegates DAE initialization and error handling here, so ZIP presents a combined device view when DAE capability is present.

Risks: DAE is entirely feature-gated, so missing the capability bit silently disables this path. Error handling treats any NFE bit as reset-worthy. Algorithm-name concatenation is length-checked, but the shared `qm->uacce->algs` buffer is still a coupling point between subsystems.

Study notes: read this after `zip_main.c` to see how DAE hooks are inserted into the ZIP error-init structure. The `*_alg()` path matters only when UACCE mode is enabled.
