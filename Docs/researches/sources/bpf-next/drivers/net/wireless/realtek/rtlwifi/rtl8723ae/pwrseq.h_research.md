# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.h`
Purpose: macro-encoded power-state transition scripts and exported aliases for the parser.

Important symbols/configuration:
- Documents six hardware states: `POFF`, `PDN`, `CARDEMU`, `ACT`, `LPS`, `SUS`.
- Step-count macros such as `RTL8723A_TRANS_CARDEMU_TO_ACT_STEPS`.
- Transition macro bodies: `RTL8723A_TRANS_CARDEMU_TO_ACT`, `...ACT_TO_CARDEMU`, `...ACT_TO_LPS`, `...LPS_TO_ACT`, etc.
- Flow aliases used by driver code: `RTL8723_NIC_PWR_ON_FLOW`, `RTL8723_NIC_DISABLE_FLOW`, `RTL8723_NIC_LPS_ENTER_FLOW`, etc.

Dependencies:
- Requires `struct wlan_pwr_cfg` and command constants from `../pwrseqcmd.h`.

Integration role:
- Serves as a declarative ABI between chipset-specific sequencing and the generic `rtl_hal_pwrseqcmdparsing` executor.

Risks:
- Macro-heavy encoding is hard to review and easy to mis-edit.
- Comments mix offsets/bit descriptions with command tuples; the tuples are the real source of truth.
- Some arrays allocate using `*_ACT_TO_CARDEMU_STEPS + *_CARDEMU_TO_PDN_STEPS` even when the sequence body differs; consumers rely on explicit end marker anyway.

Study notes:
- Useful for auditing suspend/LPS/NIC-disable behavior without tracing imperative C.
