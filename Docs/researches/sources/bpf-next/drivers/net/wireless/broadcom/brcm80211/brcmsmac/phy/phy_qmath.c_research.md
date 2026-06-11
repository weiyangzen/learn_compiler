# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.c

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.c`
- Purpose: fixed-point helper layer for PHY code. It implements saturating 16/32-bit add/sub/shift, Q-format multiply, sign-bit normalization, and a table/interpolation based `qm_log10()`.
- Important symbols: `qm_mulu16()` returns the high 16 bits of a 16x16 unsigned product; `qm_muls16()` is a signed Q15-style multiply with a special `0x8000 * 0x8000` saturation case; `qm_add16()/qm_add32()` and `qm_sub16()` saturate; `qm_shl16()/qm_shl32()` emulate saturating left shift by repeated doubling; `qm_norm32()` counts redundant sign bits; `qm_log10()` uses `log_table[]`, `LOG_TABLE_SIZE`, `LOG2_LOG_TABLE_SIZE`, `Q_LOG_TABLE`, and `LOG10_2`.
- Dependencies: only includes [`phy_qmath.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h), and relies on kernel-style integer typedefs (`u16`, `s16`, `s32`, `u32`).
- Integration role: this is reusable math infrastructure for PHY calibration/estimation code that must avoid floating point and preserve hardware-oriented Q-format behavior.
- Risks: `qm_log10()` visibly assumes a positive, normalized-or-near-normalized input but does not reject `N <= 0`; the comment admits accuracy depends on normalization. Right shifts of signed values are also relied on for arithmetic behavior. Saturating shifts via repeated addition are simple but potentially slow in hot paths.
- Study notes: read `qm_log10()` as “normalize -> table lookup on leading bits -> interpolate with next 16 bits -> adjust exponent/Q-format -> convert log2 to log10”.
