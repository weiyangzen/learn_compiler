# Research: sources/bpf-next/drivers/phy/motorola/phy-mapphone-mdm6600.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/motorola/phy-mapphone-mdm6600.c`
GPIO-controlled PHY/power-sequencing driver for the Motorola MDM6600 modem. It is not a register-programming PHY; it orchestrates boot, wake, shutdown, and runtime keepalive around shared GPIO lines.

Important symbols:
- Timing constants such as `PHY_MDM6600_PHY_DELAY_MS`, `PHY_MDM6600_ENABLED_DELAY_MS`, `PHY_MDM6600_WAKE_KICK_MS`.
- GPIO line enums for control, boot mode, command, and status buses.
- `enum phy_mdm6600_cmd` / `enum phy_mdm6600_status`: small GPIO-encoded protocol to the modem.
- `struct phy_mdm6600`: GPIO arrays, delayed works, `completion ack`, and state flags `enabled/running/awake/status`.
- `phy_mdm6600_device_power_on()` / `_power_off()`: top-level modem lifecycle logic.
- `phy_mdm6600_modem_wake()` and runtime PM hooks: periodic wake kick for `n_gsm`-style users.

Dependencies:
- GPIO consumer arrays for `"motorola,mode"`, `"motorola,status"`, `"motorola,cmd"`, plus named control GPIOs.
- Generic PHY framework.
- Runtime PM.
- Optional wake IRQ reuse of `mode1` after boot.

Integration role:
- Exposes a generic PHY whose `.init/.power_on/.power_off` merely gate the modem USB PHY enable line.
- Separately powers up the modem in probe, waits for asynchronous status completion, then enables runtime PM wake maintenance.
- The shared bootmode lines are reconfigured from outputs into OOB wake signaling after boot.

Risks:
- Probe sleeps for `PHY_MDM6600_PHY_DELAY_MS + 500`, so initialization is intentionally slow and synchronous.
- `completion ack` is reused across state transitions without visible `reinit_completion()`, so repeated waits rely on edge-triggered status work behavior remaining valid.
- Heavy dependence on exact GPIO wiring and modem timing; failures become long boot/shutdown timeouts.
- Runtime wake logic continuously reschedules delayed work while active; this is power-sensitive and easy to mis-sequence.

Study notes: split the file into three layers:
1. generic PHY callbacks,
2. modem command/status GPIO protocol,
3. runtime PM wake maintenance.
The actual “PHY” part is thin; most complexity is modem bring-up and shared-line repurposing.
