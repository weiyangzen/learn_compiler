# Research: sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_main.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_main.c`
Purpose: PCI/QM driver for the HiSilicon SEC accelerator. It handles probe/remove, PF/VF configuration, capability discovery, SVA/IOMMU tuning, debugfs exposure, hardware init, and RAS/error handling.

Important symbols/configuration: module params `pf_q_num`, `ctx_q_num`, `vfs_num`, `uacce_mode`; capability tables `sec_basic_info[]` and `sec_cap_query_info[]`; `sec_devices` list hooks into generic QM crypto registration; `sec_err_ini` supplies SEC-specific reset/error callbacks to the common QM layer.

Dependencies: PCI, PM runtime, debugfs, IOMMU, UACCE, and the generic HiSilicon QM framework. It also depends on `sec_register_to_crypto()` / `sec_unregister_from_crypto()` from `sec_crypto.c`.

Integration role: this is the device-management half of SEC. It creates and starts the QM, stores capability registers, publishes algorithm bitmaps, sets controller/global state, and delegates actual crypto request handling to `sec_crypto.c`.

Risks: hardware-version branches are extensive (`QM_HW_V1/V2/V3`), especially for SVA registers, clock gating, and error masks. Capability tables drive most policy; a bad table entry can misconfigure queues or advertise unsupported algorithms. Debugfs and reset/error code touch many registers directly and should be treated as hardware-contract code.

Study notes: the probe path is `sec_probe -> sec_qm_init -> sec_probe_init -> hisi_qm_start -> sec_debugfs_init -> hisi_qm_alg_register`. For failure/recovery behavior, trace `sec_err_info_init`, `sec_hw_error_enable`, and `sec_get_err_result`.
