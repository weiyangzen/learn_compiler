# Research: sources/bpf-next/drivers/phy/tegra/xusb.h

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/tegra/xusb.h`
Purpose: Shared internal interface for Tegra XUSB padctl drivers. It defines the descriptor model, runtime objects, helper inlines, SoC ops tables, and exported per-SoC `tegra_xusb_padctl_soc` declarations.

Important symbols/configuration:
- Descriptor layer: `tegra_xusb_lane_soc`, `tegra_xusb_pad_soc`, `tegra_xusb_padctl_soc`.
- Runtime layer: `tegra_xusb_lane`, `tegra_xusb_pad`, `tegra_xusb_port`, `tegra_xusb_padctl`, plus typed wrappers for USB2/USB3/HSIC/ULPI/PCIe/SATA lanes/pads/ports.
- Extensibility hooks:
  - `struct tegra_xusb_lane_ops` for per-lane probe/remove, IDDQ, sleepwalk, wake, remote-wake detection.
  - `struct tegra_xusb_padctl_ops` for SoC probe/remove, suspend/resume, VBUS override, LFPS, USB3 context save, UTMI helpers.
  - `struct tegra_xusb_port_ops` for port lifecycle and lane mapping.
- Access helpers `padctl_readl()`, `padctl_writel()`, and `padctl_readl_poll()` wrap MMIO with debug logging.

Dependencies/integration:
- Used by all Tegra XUSB source files in this subset.
- Pulls in generic kernel types for mutexes, workqueues, USB role/OTG, polling, regulators, and clocks.
- Public helper declarations at bottom match the implementations exported from `xusb.c`.

Risks:
- `struct tegra_xusb_lane_map` contains a `func` member, but current generic mapping helper only uses `port`, `type`, and external `function`; this may reflect unused/leftover design.
- Several typed `to_*()` helpers assume the correct container type; mismatched use, as seen in `xusb-tegra186.c`, compiles cleanly and is easy to miss.
- `padctl_readl_poll()` returns `u32` but semantically carries an error code from `readl_poll_timeout()`.

Study notes:
- This header defines the driver’s real abstraction boundary.
- The `*_soc` structs are the main “configuration language” for new SoC support.
