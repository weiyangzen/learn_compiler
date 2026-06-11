# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/ahb.h

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/ahb.h`
- Purpose: AHB-private declarations for ath12k. It defines transport constants, UserPD and RootPD timing/IDs, the AHB per-device state struct, per-family ops/driver registration types, and the public register/unregister entrypoints.
- Important symbols/config: timeout and firmware-name constants such as `ATH12K_ROOTPD_READY_TIMEOUT`, `ATH12K_USERPD_*_TIMEOUT`, `ATH12K_AHB_FW_PREFIX`, and `ATH12K_AHB_FW2`; enums `ath12k_ahb_userpd_irq` and `ath12k_ahb_smp2p_msg_id`; `struct ath12k_ahb` storing clocks, rproc/notifier state, SMEM states, completions, UserPD IRQs, and family ops; `struct ath12k_ahb_driver` / `struct ath12k_ahb_device_family_ops` for family registration.
- Dependencies/integration: includes `remoteproc/qcom_rproc.h`, `platform_device.h`, and `core.h`. `ath12k_ab_to_ahb()` assumes `ab->drv_priv` contains this struct, which is established by `ath12k_core_alloc()` in `ahb.c`.
- Risks: the cast-based `ath12k_ab_to_ahb()` is fast but fragile if allocation/layout assumptions change. `struct ath12k_ahb` contains `const struct ath12k_ahb_ops *ahb_ops`, but that type is not defined in this file, so readers need another header for the full contract.
- Study notes: this header is mostly transport scaffolding. The most useful mental model is that `struct ath12k_ahb` extends `struct ath12k_base` with Qualcomm platform-boot state, while `ath12k_ahb_driver` lets each supported device family supply a small amount of platform-specific behavior.
