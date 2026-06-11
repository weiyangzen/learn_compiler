# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h`
- Purpose: public interface for the PHY fixed-point math helpers implemented in `phy_qmath.c`.
- Important symbols: prototypes for `qm_mulu16`, `qm_muls16`, `qm_add32`, `qm_add16`, `qm_sub16`, `qm_shl32`, `qm_shl16`, `qm_shr16`, `qm_norm32`, and `qm_log10`.
- Dependencies: includes `<types.h>` for the fixed-width typedefs and uses a normal include guard `_BRCM_QMATH_H_`.
- Integration role: this is the narrow ABI surface for math utilities used elsewhere in the PHY subtree; the function signatures encode the intended Q-format and saturation behavior.
- Risks: no semantic annotations in the interface beyond names, so callers must already know the Q-format contract, especially for `qm_muls16()` and `qm_log10()`.
- Study notes: treat this header as the contract layer; most of the behavioral detail lives in the `.c` comments.
