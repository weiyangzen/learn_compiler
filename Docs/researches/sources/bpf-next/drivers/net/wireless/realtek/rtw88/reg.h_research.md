# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/reg.h

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/reg.h`
Purpose: shared hardware register map and bitfield definitions for `rtw88` Realtek chips. It is effectively the low-level hardware ABI used by common code and chip-specific drivers.

Important symbols/configuration:
- Register offsets cover power/clock (`REG_SYS_FUNC_EN`, `REG_MCUFW_CTRL`), DMA/queueing (`REG_TXDMA_PQ_MAP`, `REG_RQPN*`), MAC/RX/TX control (`REG_CR`, `REG_RCR`), coexistence (`REG_BT_COEX_*`, `LTE_*`), BB/RF control, USB PHY access, and RF register numbers.
- Field helpers encode/decode packed values, e.g. `BIT_VENDOR_ID(x)`, `BIT_GET_CHIP_VER(x)`, `BIT_RXPSF_*`, `BIT_RQPN_*`.
- Convenience masks such as `FW_READY`, `MAC_TRX_ENABLE`, `DIS_DPD_RATEALL` are used as composite status/control words.

Dependencies:
- Relies on kernel bit macros like `BIT()`, `GENMASK()`, and mask constants such as `MASKBYTE0`.
- Consumed by both common code and chip drivers like `rtw8703b.c` and `rtw8723d.c`.

Integration role:
- Centralizes numeric register/bit constants so higher-level helpers can perform MMIO/RF transactions without embedding magic numbers.

Risks:
- Many aliases reuse the same offsets for variant-specific meanings (`REG_SYS_PW_CTRL`/`REG_APS_FSMCO`, `REG_BCNQ_BDNY_V1`/`REG_BCNQ_BDNY`).
- There are duplicate defines (`REG_WLRF1`, `REG_CR`, `BIT_APP_PHYSTS`), which are harmless if identical but make auditing harder.
- Semantic correctness depends on chip generation; using the wrong bit on the wrong chip is an easy failure mode.

Study notes:
- Read this as a hardware dictionary, not logic.
- Track which registers are used by each chip driver; the same offset often has family-specific interpretation.
