# Research: sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre_main.c

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre_main.c`
- Purpose: HPRE PCI/QM driver proper. It handles probe/remove, hardware init, capability discovery, error handling, PM/SR-IOV/UACCE integration, debugfs wiring, and registration into the shared HiSilicon QM framework.
- Important symbols/config:
  - Module params: `uacce_mode`, `pf_q_num`, `vfs_num`.
  - Capability tables: `hpre_basic_info` and `hpre_cap_query_info`.
  - Debug register maps: `hpre_com_dfx_regs`, `hpre_cluster_dfx_regs`, `hpre_diff_regs`.
  - Error plumbing is grouped under `hpre_err_ini` and helpers like `hpre_hw_error_enable()`, `hpre_get_err_result()`, `hpre_dev_is_abnormal()`.
  - `hpre_devices` is the shared device list used for QM queue allocation and crypto registration.
- Dependencies:
  - PCI, ACPI `_DSM`, PM runtime, debugfs, UACCE, SR-IOV, and the common `hisi_qm` infrastructure.
  - Uses many generic QM services: init/start/stop/uninit, alg registration, list management, PM/error recovery, DFX/debugfs helpers.
- Integration role:
  - `hpre_qm_init()` populates `struct hisi_qm`, fetches capability registers, and publishes supported algorithm names.
  - `hpre_probe()` sequences QM init -> hardware init -> QM start -> debugfs -> crypto/uacce registration -> optional SR-IOV.
  - `hpre_create_qp()` is the allocator that `hpre_crypto.c` uses to get hardware queues for RSA/DH/ECC work.
- Risks:
  - Hardware init is register-heavy and version-conditional (`QM_HW_V2` vs `V3+`), with many magic masks and timeouts; bring-up regressions are likely to be platform-specific.
  - ACPI `_DSM` is mandatory on some paths (`hpre_cfg_by_dsm()` for Kunpeng 920 behavior); firmware mismatches can block init.
  - Error handling mixes device-local and QM-global masks/shutdown controls; subtle mistakes here affect reset and reporting behavior.
  - Debugfs/control files can issue cluster inquiries and clear-on-read toggles against live hardware.
- Study notes:
  - Good top-down path: `hpre_probe()` -> `hpre_qm_init()` -> `hpre_probe_init()` -> `hpre_set_user_domain_and_cache()`.
  - Version split matters:
    - V1 is rejected.
    - V2 has PASID/DSM/FLR quirks and RSA-only type enable.
    - V3+ adds ECC enable, clock gating, prefetch/SVA handling, and type-rate shaping.
  - `hpre_check_alg_support()` gates algorithm registration using capability register `HPRE_DRV_ALG_BITMAP`.
