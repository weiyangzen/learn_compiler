# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.h`
Purpose: shared firmware constants, header parsing helpers, and H2C payload layout for RTL8192D.

Important symbols/configuration: download address/page sizing macros, `IS_FW_HEADER_EXIST()`, firmware header field extractors, bit masks for RAID/rate-mask/short-GI/MACID packing, and `struct rtl92d_rate_mask_h2c`.

Dependencies/integration: used by both common firmware helpers and PCI-specific firmware download/rate-mask code. The packed H2C struct is the ABI boundary between driver and device firmware.

Risks/study notes: firmware-header detection accepts multiple signatures, which matters when tracing variant support. The bitfield-packing macros define an on-wire format; changing them is firmware-ABI sensitive.
