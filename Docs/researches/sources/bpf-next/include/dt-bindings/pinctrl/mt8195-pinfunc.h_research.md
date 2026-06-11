# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8195-pinfunc.h

Source group: `group-003735-88814c520f43`
Grouped report: `Docs/researches/groups/group-003735-88814c520f43_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8195-pinfunc.h`
- **Purpose:** MT8195 pinmux binding header, defining mux constants for `GPIO0` through `GPIO143`.
- **Important symbols/configuration:** Same encoding pattern, but the visible function set is notably multimedia- and platform-heavy: `MSDC0/1/2`, `TDMIN`, `I2SIN/I2SO*`, `DMIC*`, `SPDIF_*`, `DP/EDP/HDMI RX/TX`, `DGI_*`, `DPI_*`, `GBE_*`, `SPIM*`, `SPINOR`, `SNFI`, `SCP_SPI*`, `SPMI_M_*`, `UFS_MPHY_*`, plus many subsystem debug/JTAG paths (`MD32`, `ADSP`, `APU`, `CCU`, `IPU`, `VPU`, `SSPM`, `MCUPM`).
- **Dependencies:** Includes `"mt65xx.h"` for `MTK_PIN_NO()`. Like the other files, this is pure preprocessor data with no runtime code.
- **Integration role:** Provides DT-consumable mux constants for MT8195 board files and kernel pinctrl descriptions. Because pin numbers and alt values compile directly into DT data, this header participates in board ABI.
- **Risks:** This header multiplexes board-critical display, storage, Ethernet, and debug signals on the same pads, so mistakes can cause hard-to-diagnose boot or bring-up failures. Naming consistency also deserves attention: the closing `#endif` comment uses `__MT8195-PINFUNC_H`, and macros like `mbistreaden_trigger`/`mbistwriteen_trigger` differ in case style from the surrounding names.
- **Study notes:** MT8195 is the most system-integration-oriented of the four files. Early pins are touch/MSDC/TDM-heavy, the middle ranges are rich in HDMI/DP/eDP and audio routing, and later ranges pivot into storage, SPI flash/NAND, and subsystem debug. If studying board bring-up, focus on the dense overlap around pins `77`-`96` and `130`-`143`.
