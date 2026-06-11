## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp_private.h`
Purpose: private wire/layout definitions for ENETC NTMP request/response buffers and control descriptors, likely shared by ENETC command submission code and firmware-facing table-management paths.

Important symbols/configuration:
- `union netc_cbd` overlays NTMP request and response header layouts on one command buffer descriptor shape.
- Length packing is encoded by `NTMP_REQ_LEN`, `NTMP_RESP_LEN`, and `NTMP_LEN(req, resp)`.
- Command bits are split into single-bit op flags (`NTMP_CMD_DELETE`, `UPDATE`, `QUERY`, `ADD`) plus `NTMP_CMD_QU`.
- Access methods are encoded via `NTMP_ACCESS_METHOD` with entry-id, exact-key, search, and ternary-key modes.
- Response status is carried in `resp_hdr.error_rr` via `NTMP_RESP_ERROR` and `NTMP_RESP_RR`.

Dependencies:
- Relies on Linux endian types and bitfield helpers.
- Pulls table-specific payload structs such as `maft_keye_data` and `maft_cfge_data` from `<linux/fsl/ntmp.h>`.

Integration role:
- Defines the ABI-visible memory layout for descriptor rings and request payloads such as MAC filter add/query and RSS table update.
- `NETC_CBDR_BD_NUM`, `NETC_CBDRCIR_INDEX`, `NETC_CBDRCIR_SBE`, and `NETC_CBDR_CLEAN_WORK` indicate expected descriptor-ring management parameters elsewhere.

Risks:
- Layout correctness is critical; any mismatch in endianness, field packing, or flexible-array sizing (`rsst_req_update.groups[]`) will break device/firmware interoperability.
- Command model allows combined bits; callers must know which combinations are legal.

Study notes:
- Treat this as a protocol-layout header, not behavior logic.
- Cross-check table IDs and payload structs in `<linux/fsl/ntmp.h>` when following actual command construction paths.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec.h`
Purpose: central hardware/driver contract for the generic Freescale/NXP FEC ENET driver family, covering register offsets, descriptor formats, quirk flags, queue metadata, and private driver state.

Important symbols/configuration:
- Dual register maps are selected by `CONFIG_M5272`; the same logical registers live at different offsets on ColdFire vs other variants.
- Descriptor ABI depends on CPU family: ARM/ARM64 use little-endian `struct bufdesc`, others use big-endian ordering/typing.
- RX/TX descriptor status bits (`BD_ENET_RX_*`, `BD_ENET_TX_*`) and extended-descriptor bits (`BD_ENET_TX_INT`, `TS`, `PINS`, `IINS`) are the core DMA contract.
- Ring sizing and memory model are defined here: `RX_RING_SIZE`, `TX_RING_SIZE`, XDP headroom/page sizing, and `FEC_XSK_TX_BUDGET_MAX`.
- `FEC_QUIRK_*` flags are extensive and drive most runtime branching in `fec_main.c`.

Dependencies:
- Pulls in clock/PTP/PM/BPF/XDP types from kernel subsystems.
- Declares shared interfaces implemented in `fec_ptp.c`.

Integration role:
- `struct fec_enet_private` is the top-level per-device state shared across probe/open/interrupt/PTP/XDP code.
- `struct fec_enet_priv_tx_q` and `struct fec_enet_priv_rx_q` define queue-local ring and buffer ownership models used throughout transmit/receive paths.
- Queue register selector macros like `FEC_R_DES_START(X)` and `FEC_DMA_CFG(X)` are the indirection layer for multi-queue hardware.

Risks:
- The header mixes hardware ABI, platform compatibility, and driver policy; incorrect quirk assignment can silently enable unsupported features.
- `TX_RING_MOD_MASK` is smaller than `TX_RING_SIZE`; code must not assume they are interchangeable.
- Endianness-dependent field ordering in `struct bufdesc` is easy to misuse in external helpers.

Study notes:
- Read this before `fec_main.c`; most nontrivial branches there are quirk- or descriptor-driven.
- The quirk list is effectively a feature matrix for supported SoC generations.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_main.c`
Purpose: main FEC network driver implementation for probe/remove, rings, NAPI, PHY/MDIO, ethtool, power management, checksum/TSO, XDP, and AF_XDP.

Important symbols/configuration:
- SoC support is encoded via `fec_devinfo` tables and `fec_dt_ids`; each compatible maps to a quirk bitset.
- Descriptor/ring helpers (`fec_enet_get_nextdesc`, `get_prevdesc`, `get_bd_index`, `get_free_txdesc_num`) are foundational for all queue logic.
- Core restart/stop/open/close lifecycle is `fec_restart`, `fec_stop`, `fec_enet_open`, `fec_enet_close`, with `fec_enet_init` handling static ring descriptor allocation.
- RX/TX datapaths split into classic skb, XDP page-pool, and XSK zero-copy modes:
  - TX: `fec_enet_txq_submit_skb`, `fec_enet_txq_submit_tso`, `fec_enet_tx_queue`, `fec_enet_xdp_xmit`, `fec_enet_xsk_xmit`.
  - RX: `fec_enet_rx_queue`, `fec_enet_rx_queue_xdp`, `fec_enet_rx_queue_xsk`.
- PM/runtime and PHY control are integrated deeply: `fec_enet_mii_*`, `fec_enet_adjust_link`, suspend/resume hooks, regulator/clock sequencing, wake-on-LAN.

Dependencies:
- Uses generic Linux networking layers: phylib, ethtool, NAPI, page_pool, XDP, AF_XDP, runtime PM, regulators, clocks, device tree.
- Depends on `fec.h` for register/descriptor ABI and on `fec_ptp.c` for PTP hooks.

Integration role:
- This is the operational center of the generic i.MX/ColdFire FEC driver family.
- Probe path builds platform state from DT, quirks, clocks, IRQs, PTP, MDIO, then registers the netdev.
- Runtime path multiplexes standard networking, hardware timestamping, multiqueue AVB, interrupt coalescing, EEE, and zero-copy receive/transmit.

Risks:
- Descriptor ownership transitions rely on strict ordering (`wmb`, `dma_wmb`, `rmb`); changes here are high-risk for rare DMA races.
- Many flows restart the MAC under feature/link/XDP changes; races around NAPI, queue stop/start, and pool replacement are subtle.
- Error handling is broad but fragmented; partial allocation/probe/open failures span DMA memory, clocks, PHYs, queues, and XSK pool state.
- Quirk-dependent behavior materially changes reset, checksum, multi-queue, endian swap, and clock delay handling; incorrect DT compatible or quirk table edits can regress working boards.

Study notes:
- Trace three end-to-end paths first: `fec_probe` -> `fec_enet_init`; `fec_enet_open` -> `fec_restart`; `fec_enet_interrupt` -> `fec_enet_rx_napi`.
- XDP/XSK support is layered on top of the classic ring model rather than being a separate driver path, so buffer-type bookkeeping in `tx_buf[].type` matters.
- The driver still supports legacy ColdFire/M5272 differences, which explains many compile-time branches.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx.c`
Purpose: separate Ethernet driver for MPC5200/MPC52xx FEC hardware, using BestComm DMA tasks instead of the generic descriptor-ring model in `fec_main.c`.

Important symbols/configuration:
- `struct mpc52xx_fec_priv` stores IRQs, mapped registers, BestComm RX/TX tasks, MDIO/PHY state, and seven-wire mode.
- Open/close path is `mpc52xx_fec_open` / `mpc52xx_fec_close`; it connects PHY, requests three IRQs, resets BestComm tasks, allocates RX skbs, then starts hardware.
- TX uses BestComm queue submission in `mpc52xx_fec_start_xmit`; RX completion is handled in `mpc52xx_fec_rx_interrupt`.
- Error recovery is simple and reset-heavy: `mpc52xx_fec_tx_timeout`, FIFO errors in `mpc52xx_fec_interrupt`, and `mpc52xx_fec_reset`.
- `mpc52xx_fec_hw_init` and `mpc52xx_fec_start` program core MAC/FIFO/MII/pause settings and multicast filters.

Dependencies:
- Uses platform OF APIs, phylib, ethtool, and Freescale BestComm (`linux/fsl/bestcomm/*`).
- Hardware register definitions come from local `fec_mpc52xx.h`.

Integration role:
- This is a distinct driver stack for MPC5200-class hardware, not a thin wrapper around `fec_main.c`.
- Module registration optionally brings up a separate MDIO driver (`mpc52xx_fec_mdio_driver`) before the MAC driver.

Risks:
- RX/TX paths drop and reacquire the spinlock around upper-stack delivery; correctness depends on BestComm queue APIs and buffer ownership staying consistent.
- RX refill strategy allocates per-packet skbs in interrupt context; low-memory behavior is handled by packet drops and buffer reuse.
- MAC register writes use direct big-endian MMIO with few abstractions, so maintenance errors are easy.

Study notes:
- Compare this file against `fec_main.c` only conceptually; the DMA model and lifecycle are materially different.
- The driver is older-style: direct IRQ-driven RX/TX completions, `ndo_get_stats`, and BestComm-specific buffer APIs.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx.h`
Purpose: register map, bit definitions, and constants for the MPC52xx FEC/BestComm driver pair.

Important symbols/configuration:
- `struct mpc52xx_fec` maps the entire MMIO register block with explicit offsets.
- Tunables are simple and fixed: `FEC_RX_BUFFER_SIZE`, `FEC_RX_NUM_BD`, `FEC_TX_NUM_BD`, `FEC_RESET_DELAY`, `FEC_WATCHDOG_TIMEOUT`.
- Defines interrupt/event masks (`FEC_IEVENT_*`, `FEC_IMASK_*`), MAC control bits (`FEC_RCNTRL_*`, `FEC_TCNTRL_*`, `FEC_ECNTRL_*`), MII frame fields, FIFO controls, reset controls, and xmit FSM flags.
- Exposes `extern struct platform_driver mpc52xx_fec_mdio_driver` for module-registration ordering.

Dependencies:
- Includes phylib types only; otherwise this is a self-contained hardware definition header for the MPC52xx branch.

Integration role:
- Shared by both `fec_mpc52xx.c` and `fec_mpc52xx_phy.c`.
- Serves as the local ABI between driver code and the MPC52xx FEC register block.

Risks:
- This register struct must match hardware exactly; padding or offset mistakes would corrupt IO.
- Endianness assumptions are implicit in users calling `in_be32/out_be32`.

Study notes:
- Read this alongside uses in `mpc52xx_fec_hw_init`, interrupt handlers, and MDIO transfer code.
- It is unrelated to the `fec.h` descriptor layout used by the generic FEC driver.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx_phy.c`
Purpose: MDIO bus driver for MPC52xx FEC hardware, split from the MAC driver so it can be registered first when enabled.

Important symbols/configuration:
- `struct mpc52xx_fec_mdio_priv` only carries mapped register access.
- `mpc52xx_fec_mdio_transfer` builds clause-22 MII frames using `FEC_MII_*` bit macros, writes `mii_data`, then polls `FEC_IEVENT_MII`.
- `mpc52xx_fec_mdio_probe` allocates `mii_bus`, maps registers from DT resource 0, sets `mii_speed`, and registers the bus with `of_mdiobus_register`.
- The exported `platform_driver mpc52xx_fec_mdio_driver` is intended for coordinated registration from the main module.

Dependencies:
- Uses OF/MDIO core APIs and the MPC52xx bus-frequency helper.
- Relies on register and bit definitions from `fec_mpc52xx.h`.

Integration role:
- Supplies the PHY-management bus for boards using the standalone MDIO compatible strings in `mpc52xx_fec_mdio_match`.
- Optional registration is controlled in `fec_mpc52xx.c` via `CONFIG_FEC_MPC52xx_MDIO`.

Risks:
- Polling waits only three 1 ms sleeps, which is simple but crude; timeout tuning is minimal.
- Only clause-22 read/write is visible here; no clause-45 support exists in this implementation.

Study notes:
- The MDIO bus is a separate platform device and not implicitly owned by the MAC driver.
- Registration ordering matters because the MAC driver expects this bus to exist first when that configuration is used.

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_ptp.c`
Purpose: PTP/1588 support for the generic FEC ENET driver, including cyclecounter/timecounter integration, PPS/perout generation, and hardware timestamp config.

Important symbols/configuration:
- Register block offsets and control bits are local to this file: `FEC_ATIME_*`, `FEC_TCSR/TCCR`, `FEC_T_CTRL_*`, compare/timer mode fields.
- `fec_ptp_read` is the cyclecounter read callback; it captures the hardware timer and applies the capture-delay workaround via `FEC_QUIRK_BUG_CAPTURE`.
- `fec_ptp_start_cyclecounter`, `fec_ptp_adjfine`, `fec_ptp_adjtime`, `fec_ptp_gettime`, and `fec_ptp_settime` implement the PHC core operations.
- PPS/perout control is handled by `fec_ptp_enable_pps`, `fec_ptp_pps_perout`, `fec_ptp_enable`, and `fec_pps_interrupt`.
- Driver state save/restore across MAC resets is explicit in `fec_ptp_save_state` and `fec_ptp_restore_state`.

Dependencies:
- Uses Linux PTP clock APIs, hrtimers, cyclecounter/timecounter, and driver-private state from `fec.h`.
- Called from `fec_main.c` during init/restart/stop and hardware timestamp ioctl handling.

Integration role:
- Extends the generic FEC driver when `bufdesc_ex` and a PTP clock are available.
- Bridges hardware timestamp bits in enhanced descriptors with kernel PHC and `SIOCSHWTSTAMP` behavior.

Risks:
- Hardware only exposes a 31-bit counter; correctness depends on periodic `timecounter_read` in `fec_time_keep` to avoid wrap ambiguity.
- PPS/perout scheduling contains edge-condition handling for start times near current time and for starts beyond the 31-bit comparison horizon.
- PTP clock access is serialized by both `ptp_clk_mutex` and `tmreg_lock`; ordering bugs here would be painful.

Study notes:
- The file mixes three concerns: PHC timekeeping, output waveform generation, and RX/TX timestamp enable flags.
- Reset persistence is a key design detail because the MAC reset path in `fec_main.c` would otherwise destroy PTP state.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/Kconfig`
Purpose: Kconfig surface for Freescale Frame Manager support and a specific DPAA erratum workaround.

Important symbols/configuration:
- `config FSL_FMAN` builds the Frame Manager stack as a tristate, gated by `FSL_SOC || ARCH_LAYERSCAPE || COMPILE_TEST`.
- It selects `GENERIC_ALLOCATOR`, `PHYLINK`, `PCS_LYNX`, and `CRC32`, which signals expected runtime/link-management and checksum dependencies.
- `config DPAA_ERRATUM_A050385` is a hidden boolean tied to `ARM64 && FSL_DPAA`, default `y`.

Integration role:
- This file controls whether the `fman` objects in the sibling `Makefile` are built.
- The erratum entry documents software constraints around DMA alignment and SG fragment sizes to avoid FMAN stalls.

Risks:
- The erratum description implies subtle data-path constraints; code touching FMAN buffer layout must preserve those alignment guarantees.
- Because `DPAA_ERRATUM_A050385` has no prompt, policy changes here are effectively build-system defaults rather than user-facing options.

Study notes:
- The help text is highly relevant for understanding later buffer-alignment code in FMAN data paths, even though no implementation is shown here.
- This file is configuration-only; behavior details must be traced in FMAN source files not included in this work item.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/Makefile`
Purpose: build wiring for the Freescale FMAN subsystem.

Important symbols/configuration:
- Adds a local include path with `subdir-ccflags-y += -I$(srctree)/drivers/net/ethernet/freescale/fman`.
- Splits the subsystem into three composite objects under `CONFIG_FSL_FMAN`:
  - `fsl_dpaa_fman.o` from `fman_muram.o fman.o fman_sp.o fman_keygen.o`
  - `fsl_dpaa_fman_port.o` from `fman_port.o`
  - `fsl_dpaa_mac.o` from `mac.o fman_dtsec.o fman_memac.o fman_tgec.o`

Integration role:
- Encodes the subsystem’s internal component boundaries: MURAM/core/service/keygen, port handling, and MAC variants.
- Connects directly to the `FSL_FMAN` Kconfig symbol.

Risks:
- The forced include path can hide header-collision issues or make local-header dependencies less obvious.
- Object grouping hints at link-time module boundaries; moving code between these groups may affect symbol visibility and init ordering.

Study notes:
- This file is a concise subsystem map for FMAN source organization.
- Use it as an index for follow-up code reading, especially to separate core FMAN logic from MAC-specific implementations.
