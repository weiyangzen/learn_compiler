# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.c

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.c`
- Purpose: implements the PHY shim object that lets PHY code call back into driver/MAC services without direct access to `brcms_hardware` / `brcms_c_info` / OS-private state.
- Key symbols: `struct phy_shim_info` stores `wlc_hw`, `wlc`, `wl`; `wlc_phy_shim_attach/detach` allocate and free it; all `wlapi_*` functions are thin wrappers over `brcms_*` timer, interrupt, SHM, MAC/PHY clock, ucode wake override, template RAM, and object-memory helpers.
- Dependencies/integration: depends on `main.h`, `mac80211_if.h`, `phy_shim.h`, and the `brcms_*` control surface; this is effectively an ABI boundary between PHY code and higher driver layers.
- Risks/study notes: almost no policy lives here, so correctness depends on caller sequencing; `wlapi_ucode_sample_init()` is intentionally empty; wrappers assume `physhim` and embedded pointers remain valid for the lifetime of PHY use.
