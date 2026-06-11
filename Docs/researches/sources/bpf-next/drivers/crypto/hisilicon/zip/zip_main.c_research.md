# Research: sources/bpf-next/drivers/crypto/hisilicon/zip/zip_main.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip_main.c`
Purpose: PCI/QM driver for the HiSilicon ZIP accelerator, including capability discovery, core/queue configuration, debugfs, reset/error handling, SVA/prefetch control, and registration of compression algorithms.

Important symbols/configuration: module params `perf_mode`, `uacce_mode`, `pf_q_num`, `vfs_num`; capability tables `zip_basic_cap_info[]` and `zip_cap_query_info[]`; `zip_devices` registers with the generic QM list; `hisi_zip_err_ini` injects ZIP- and DAE-specific reset/error callbacks. `zip_dev_algs[]` maps hardware capability bits to exposed UACCE algorithm strings.

Dependencies: PCI, PM, debugfs, UACCE, the common QM framework, and `dae_main.c` plus `zip_crypto.c` for the request/algorithm layers.

Integration role: this is the device-management anchor for ZIP. It brings up the controller, publishes capabilities, wires debugfs, and invokes `hisi_qm_alg_register()` so `zip_crypto.c` can expose `acomp` algorithms.

Risks: the file mixes ZIP and DAE error handling, SVA/prefetch, PF/VF setup, and debug plumbing, so reset sequencing is hardware-contract heavy. Some interrupt mask registers use inverse semantics (`~err_mask`), making audits error-prone. Capability-table shifts/masks are central to core enablement and algorithm advertisement.

Study notes: start from `hisi_zip_probe()`. For hardware setup, the key path is `hisi_zip_qm_init -> hisi_zip_set_user_domain_and_cache`. For recovery logic, read `hisi_zip_get_err_result()` together with the DAE helpers.
