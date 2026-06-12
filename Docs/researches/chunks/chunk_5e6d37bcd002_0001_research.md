# Chunk Research: chunk_5e6d37bcd002_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/reg.h`
Line range: 1-7054

## Scope

This chunk is the first 7054 lines of the Realtek rtw89 register-definition header. It contains no executable functions or structs; its public surface is a large macro API of register offsets (`R_AX_*`, `R_BE_*`), bit fields (`B_AX_*`, `B_BE_*`), literal selector values (`MAC_AX_*`, `RTW89_*`, `S_*`, `PRELD_*`, etc.), and composite masks used by the MAC/HCI/SER/power/coexistence code.

The chunk covers the complete legacy AX register-map section from the header guard through AX CMAC end markers, then starts the newer BE register-map section and stops mid-BE protocol aggregation register at `R_BE_AGG_BK_0` line 7054. Lines after 7054 continue the BE PTCL/TMAC/RMAC definitions and are outside this chunk.

## Exposed APIs

- Header guard and licensing: `__RTW89_REG_H__` starts at lines 1-6. There are no includes in this chunk; it assumes Linux bit macros and helpers such as `BIT()`, `GENMASK()`, and `u32_encode_bits()` are visible through including translation units.
- AX system/power/firmware API: low-address `R_AX_*` macros define sys-on, efuse, GPIO, HCI, low-power, scoreboard, PCIE MIO, WCPU firmware download/status, RPWM/CPWM, boot reason, UDM debug, XTAL SI, and power-state registers. Key examples include `R_AX_SYS_PW_CTRL`, `R_AX_WCPU_FW_CTRL`, `R_AX_RPWM`, `R_AX_IC_PWR_STATE`, and their associated bit masks.
- AX HCI/DMAC/DLE API: registers around `0x1000`, `0x8000`, `0x8400`, and `0x8800-0x9fff` define HAXI/USB/PCIe DMA control, latency tolerance reporting, H2C/C2H doorbells, DMAC enables, dispatcher error masks, HCI flow-control page quotas, WDE/PLE buffer engines, WDRLS, BBRPT, CPU IO, MPDU TX/RX, security engine, station scheduler, and TX packet control.
- AX CMAC/TMAC/RMAC API: registers starting at `R_AX_CMAC_REG_START`/`0xC000` expose per-band CMAC enable/clock controls, RF mode, rate masks, scheduler timing, beacon/TSF/MBSSID, protocol/common settings, aggregation, response/TRX protocol, beamforming response, RX filters, address CAM, PPDU stats, RMAC errors, TX power, coexistence, and antenna/path tables. Many have `_C1` aliases for band/MAC1 offsets.
- AX composite masks: macros such as `B_AX_HOST_DISP_IMR_CLR/SET`, `B_AX_WDE_IMR_CLR/SET`, `B_AX_PLE_IMR_CLR/SET`, `B_AX_TXPKTCTL_IMR_*`, `B_AX_RMAC_IMR_*`, and `DEFAULT_AX_RX_FLTR` encode expected driver policies for clearing and enabling interrupt/error bits.
- BE system/DMAC/CMAC API: the second major section starts with `R_BE_SYS_ISO_CTRL` and defines BE power/isolation, efuse, GPIO, HCI, scoreboard, firmware, WDT, AXIDMA, dispatcher, WDE/PLE, WDRLS, BBRPT, CPU IO, MPDU/security/TXPKTCTL, BTC/PTA/power tables, and the beginning of BE CMAC/PTCL definitions through line 7054.
- BE composite masks: BE equivalents such as `B_BE_PL_AXIDMA_IDCT_MSK_CLR/SET`, `B_BE_DISP_*_IMR_CLR/SET`, `B_BE_WDE_ERR_IMR_CLR/SET`, `B_BE_PLE_ERR_IMR_CLR/SET`, `B_BE_SEC_ERROR_IMR_CLR/SET`, `B_BE_CMAC_FUNC_EN_SET`, and `B_BE_CK_EN_SET` are intended as policy bundles for chip-specific init and SER/error handling.

## Control Flow

There is no runtime control flow in this header. The effective control flow is created by call sites that use these macros in register read/write helpers:

- Firmware download and boot paths poll or set `R_AX_WCPU_FW_CTRL`/`R_BE_WCPU_FW_CTRL`, `*_FWDL_*`, `*_H2C_PATH_RDY`, and halt H2C/C2H registers.
- MAC init and reset paths enable blocks through `R_AX_DMAC_FUNC_EN`, `R_AX_CMAC_FUNC_EN`, `R_BE_CMAC_FUNC_EN`, and clock registers, then configure queue quotas and interrupt masks.
- SER/error paths clear and enable interrupt masks using the composite `*_IMR_CLR` and `*_IMR_SET` macros, then read matching `*_ISR`/error-flag registers.
- Per-band code maps `_C1` registers by adding or selecting the MAC1 address variant; code must use the correct AX/BE register family and version suffix.
- RX/TX policy code derives filtering, forwarding, aggregation, beacon timing, PPDU reporting, and power/coexistence behavior by composing these masks into register writes.

## State Modeled

- Hardware power and isolation state: sys power control, LPS/resume, WL/BT power, memory deep-sleep/light-sleep, IC power state, XTAL/PLL, WDT state.
- Firmware/host communication state: WCPU/DCPU download state, H2C/C2H doorbells, scoreboard lines, RPWM/CPWM sequence/state bits, UDM debug counters and halt/error codes.
- DMA and buffer state: HAXI/AXIDMA busy/stop bits, HCI flow-control pages, WDE/PLE quota/page/free-page state, CPU IO packet-id status, release-report queues.
- MAC operating state: CMAC/TMAC/RMAC enable and clock state, RF bandwidth mode, scheduler backoff/SIFS/MU-EDCA, beacon/TSF/DTIM/MBSSID settings, RX filter policy, address/BA CAM control, PPDU/CSI/beamforming report routing.
- Error and recovery state: dispatcher, DLE, WDE/PLE, WDRLS, BBRPT, MPDU, security, TXPKTCTL, scheduler, PHY interface, TMAC/RMAC, AXIDMA, WDT, and CMAC error indicators and masks.
- Coexistence and power-limit state: PTA/GNT control, BT/LTE coexistence, MACID antenna/path/power-limit base addresses, transmit power tables and force controls.

## Dependencies

- Compiler/preprocessor dependencies: all masks rely on `BIT()` and `GENMASK()` definitions; `DEFAULT_AX_RX_FLTR` also relies on `u32_encode_bits()` and a visible `u32` type.
- Driver dependencies: the header is included broadly by rtw89 core, MAC, BE MAC, firmware, PCI/USB, efuse, SER, PHY, debug, coex, and chip files. Observed consumers include `mac.c`, `mac_be.c`, `fw.c`, `core.c`, `ser.c`, `pci*.c`, `usb.c`, and chip-specific files such as `rtw8852*.c` and `rtw8922*.c`.
- Chip-family dependency: AX and BE registers are not interchangeable. AX chips use `R_AX_*` and `B_AX_*`; BE chips use `R_BE_*` and `B_BE_*`, often with widened fields, different offsets, and new bits for 802.11be/EHT, DCPU, MLO, 320 MHz, expanded WDE/PLE queues, and extended coexistence.
- Version dependency: `_V1`, `_V01`, and `_C1` suffixes are semantically important. `_C1` generally names band/MAC1 register addresses; `_V1`/`_V01` select chip-cut or generation-specific bit layout and composite policies.
- Register alias dependency: some offsets are intentionally reused under different names for different interpretations or generations, so call sites must know the active chip generation and register mode before reading or writing.

## Risks

- Macro collisions are easy in this file. Some bit names are redefined or reused across AX/BE families and register interpretations, and suffixes carry critical meaning. A wrong suffix can silently program the wrong bit layout.
- Alias offsets increase review risk: for example, AX HAXI/PCIE debug and AX/BE error/control registers sometimes share addresses with different names. This is normal for hardware maps, but it makes mechanical renames or broad substitutions unsafe.
- Composite masks encode policy, not just hardware layout. Changing one bit in an `*_IMR_SET` or `*_IMR_CLR` macro can alter which hardware errors trigger recovery, logging, or interrupts across multiple chips.
- Many masks use full-width or literal constants (`GENMASK(31, 0)`, `0xFFFFFFFF`, chip-specific magic values). These are hard to validate locally without register documentation or hardware behavior.
- Line-range boundary risk: this chunk stops at line 7054 inside the BE PTCL aggregation/control area. Any conclusions about BE CMAC/PTCL completeness must be merged with the next chunk.
- External macro dependency risk: because this header does not include bitops headers itself, standalone parsing or extraction tools must provide definitions for `BIT`, `GENMASK`, `u32`, and `u32_encode_bits`.

## Unresolved Cross-Chunk References

- The BE PTCL section beginning with `R_BE_PTCL_COMMON_SETTING_0` and `R_BE_AGG_BK_0` continues after line 7054; later aggregation, TMAC, RMAC, PHY interface, TX power, and filter definitions are not visible here.
- The file-level `#endif` is outside this chunk, so this report does not cover the complete header shape.
- Consumers determine which composite mask variant is selected for each chip. This chunk shows the variants but not the complete chip ops tables or runtime branching that choose them.
- Firmware command semantics behind scoreboard, halt, UDM, H2C/C2H, RPWM/CPWM, and WCPU/DCPU status bits are only named here; their full protocol interpretation is in firmware/MAC code and possibly later docs.
- Hardware meaning for magic constants such as preload entry counts, timing constants, power-table ranges, coexistence parameters, and filter forwarding patterns requires cross-reference with chip-specific init tables and Realtek register documentation.
