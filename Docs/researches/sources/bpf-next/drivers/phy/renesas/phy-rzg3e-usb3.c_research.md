# Research: sources/bpf-next/drivers/phy/renesas/phy-rzg3e-usb3.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/renesas/phy-rzg3e-usb3.c`
- Purpose: RZ/G3E-specific USB3 PHY bring-up driver that performs explicit USB2 test-mode and USB3 test-mode initialization sequences, including RAM init polling and sleep/resume reinitialization.
- Important symbols/config: `struct rz_usb3` holds MMIO base, shared reset, and `skip_reinit`. `rzg3e_phy_usb2test_phy_init()` and `rzg3e_phy_usb3test_phy_init()` encode the documented register programming sequence; `readl_poll_timeout_atomic()` waits for SRAM init completion.
- Dependencies/integration: generic PHY provider plus reset control and runtime PM. Sleep PM uses `NOIRQ_SYSTEM_SLEEP_PM_OPS`, with resume fully re-running hardware init and then setting `skip_reinit` so later `phy->init` calls do not repeat it.
- Risks/study notes: the code is sequence-sensitive and register-name-light, so any silicon errata would be hard to localize. `suspend()` does `pm_runtime_put()` unconditionally and asserts reset; the design assumes runtime PM refs are balanced elsewhere and that reset loss always requires a full reinit.
