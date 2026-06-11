## `sources/bpf-next/drivers/net/ethernet/amd/a2065.c`
Purpose/integration: Zorro-II Amiga A2065 net driver around the Am7990 LANCE; `lance_private`, `lance_init_block`, `load_csrs()`, ring setup, RX/TX handlers, multicast retry timer, and `a2065_driver` wire it into `net_device_ops` and the Zorro bus. Dependencies are Linux net core, Zorro resource management, Amiga IRQ/ZTWO helpers, and register/descriptor definitions from `a2065.h`.
Risks/study notes: The TX-ring init loop uses `for (i = 0; i <= 1 << lp->lance_log_tx_bufs; i++)`, which visibly overruns a 4-entry ring by touching index 4; address handling (`LANCE_ADDR`, `int` casts, byte-swapped MAC programming) is highly 32-bit/endian specific. RX/TX reset paths are straightforward but rely on stop/reinit cycles, so this file is a good reference for old shared-RAM LANCE patterns and their fragility.

## `sources/bpf-next/drivers/net/ethernet/amd/a2065.h`
Purpose/integration: Hardware ABI header for A2065/LANCE: register layout (`lance_regs`), CSR bits, mode bits, RX/TX descriptor structs, error flags, and board memory offsets (`A2065_LANCE`, `A2065_RAM`). `a2065.c` depends on these layouts matching device-visible memory exactly.
Risks/study notes: No packing attributes are used, so correctness depends on the compiler’s natural layout matching the hardware contract; all field widths are therefore ABI-critical. This header is the place to verify ownership bits, two’s-complement buffer lengths, and the board RAM map before reasoning about the `.c` file.

## `sources/bpf-next/drivers/net/ethernet/amd/amd8111e.c`
Purpose/integration: Full PCI AMD8111E 10/100 driver with MMIO/DMA rings, NAPI RX polling, MII/PHY access, ethtool/ioctl support, WOL, suspend/resume, interrupt coalescing, and dynamic IPG tuning; `amd8111e_probe_one()` binds it into the PCI subsystem. Dependencies include PCI, DMA API, NAPI, MII/ethtool, optional VLAN offload, and the register/descriptor contract from `amd8111e.h`.
Risks/study notes: RX has a visible bug path in `amd8111e_rx_poll()` where `netdev_alloc_skb()` failure `continue`s before rearming/advancing the descriptor, which can stall RX; TX descriptor VLAN tag fields are not obviously cleared on reuse, so stale tag metadata is a risk. The coalescing/IPG code is substantial and worth studying as a period example of adaptive interrupt/timing heuristics layered on a simple ring driver.

## `sources/bpf-next/drivers/net/ethernet/amd/amd8111e.h`
Purpose/integration: Central AMD8111E register map and software contract: command-style MMIO bit definitions, MIB counters, descriptor formats, MTU/ring sizing constants, coalescing/IPG structs, and the large `amd8111e_priv` state object. The `.c` file uses it as both the hardware spec and the driver-private schema.
Risks/study notes: The custom `amd8111e_writeq` macro is device-quirk-specific and alignment/endian sensitive; it is a key ABI detail because the normal kernel `writeq` was explicitly considered unsuitable here. The header also declares mutable globals (`card_idx`, module-param arrays, `chip_version`) directly, which is acceptable only because this header is effectively single-consumer in this subset.

## `sources/bpf-next/drivers/net/ethernet/amd/ariadne.c`
Purpose/integration: Amiga Zorro-II Ariadne driver for the Am79C960/PCnet-ISA, with shared on-board RAM rings, custom word-copy helper `memcpyw()`, open/close/interrupt/TX/RX paths, and Zorro probe/remove plumbing. It depends on `ariadne.h` for already-byte-swapped register constants and descriptor formats.
Risks/study notes: The driver assumes a mostly UP/legacy environment and uses minimal synchronization; multicast changes fully stop/reinit the chip, and non-promiscuous multicast filtering is intentionally coarse. `ariadne_open()` starts the queue before `request_irq()`, so an IRQ-request failure leaves partial open-state setup visible.

## `sources/bpf-next/drivers/net/ethernet/amd/ariadne.h`
Purpose/integration: Register/descriptor definition header for Ariadne’s Am79C960 plus the unrelated MC68230 block present on the board; it provides swapped CSR/ISACSR values, RX/TX flag bits, board offsets, and the shared-memory layout assumptions used by `ariadne.c`. This is the authoritative hardware map for that driver.
Risks/study notes: Comments explicitly warn that values are already byte-swapped and that RAM should be accessed as words, so endianness mistakes here would corrupt every CSR/RMD/TMD operation. The header is dense but useful as a compact reference for classic PCnet-ISA register semantics.

## `sources/bpf-next/drivers/net/ethernet/amd/atarilance.c`
Purpose/integration: Atari VME/ST/TT LANCE driver with manual hardware probing over fixed candidate addresses, per-board copy behavior (`slow_memcpy`), Riebl/PAM card-type detection, reserved-memory avoidance, and direct module-managed lifetime. It plugs into net core without a bus framework and handles IRQ allocation during probe, not open.
Risks/study notes: `set_multicast_list()` returns immediately when `netif_running(dev)` is true, which is the opposite of normal `ndo_set_rx_mode` behavior and looks like a visible logic bug; probe logic also temporarily rewrites candidate memory/IO and bus-error vectors, so it is invasive by design. This file is a good study case for pre-modern, machine-specific probing and for how memory layout constraints leak into packet-buffer placement.

## `sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.c`
Purpose/integration: Platform driver for Alchemy Au1x00 on-chip Ethernet using register-backed “rings” (four TX/four RX MMIO descriptors), coherent buffer pools, PHY framework/MDIO support, ethtool, and simple interrupt handling. Core symbols are `au1000_enable_mac()`, `au1000_mii_probe()`, `au1000_init()`, `au1000_rx()`, `au1000_tx()`, and `au1000_probe()`.
Risks/study notes: `au1000_rx()` has a visible drop-path bug: on SKB allocation failure it `continue`s without rearming the descriptor or advancing `rx_head`; `au1000_ReleaseDB()` also appears to build the free list incorrectly by linking the old head to the new node instead of the reverse. The PHY fallback search in `au1000_mii_probe()` is also suspicious, making this file notable for both PHY-framework integration and subtle ring/resource-management hazards.

## `sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.h`
Purpose/integration: Defines the Au1x00 MAC register structs, MMIO TX/RX descriptor register layouts, fixed buffer counts/sizes, buffer-descriptor pool objects, and `au1000_private`. `au1000_eth.c` uses it as the full software-visible hardware contract.
Risks/study notes: The design hard-codes small descriptor counts and `MAX_BUF_SIZE 2048`, so feature scope is intentionally limited to the on-chip MAC model shown here. Study this header together with the `.c` file to understand why “descriptors” are not memory-resident rings but MMIO register banks.

## `sources/bpf-next/drivers/net/ethernet/amd/declance.c`
Purpose/integration: DECstation LANCE driver spanning three hardware forms (`ASIC_LANCE`, `PMAD_LANCE`, `PMAX_LANCE`), with custom copy routines for odd DMA/halfword layouts, TC-bus and platform probing, shared-memory init-block/ring management, multicast timer retry, and optional IOASIC DMA-error IRQ handling. It integrates through both a `tc_driver` and ad hoc platform probing.
Risks/study notes: The `lib_ptr`/`rds_ptr`/`tds_ptr` offset macros encode hardware-type-specific padding rules and are the key to understanding the file; mistakes there would silently corrupt descriptor access. As in other legacy LANCE drivers, open paths start the queue before `request_irq()`, and the module init path does not strongly report “no platform device found” if TC driver registration succeeded.

## `sources/bpf-next/drivers/net/ethernet/amd/hplance.c`
Purpose/integration: Thin HP300 DIO wrapper around generic `7990.h` LANCE code; this file mainly probes the board, decodes the MAC from nibble-encoded NVRAM, provides board-specific RAP/RDP accessors with ACK polling, and enables/disables board-level interrupts. Most datapath logic is delegated to the included generic LANCE implementation, which is not visible here.
Risks/study notes: The RAP/RDP helpers spin until `LE_ACK` without any timeout, so a broken board can hang the CPU in register access. Because generic logic is hidden in `7990.h`, the important study angle here is how board-specific glue supplies memory addresses, endianness (`LE_C3_BSWP`), and IRQ gating.

## `sources/bpf-next/drivers/net/ethernet/amd/hplance.h`
Purpose/integration: Minimal HP Lance board-definition header with DIO register offsets, status/interrupt bits, and offsets for LANCE regs, RAM, and NVRAM. `hplance.c` uses it to interpret the board shell around the generic 7990 core.
Risks/study notes: The interesting ABI detail is the nibble-per-byte MAC storage in NVRAM and the `LE_ACK` handshake requirement for every register access. This header is small but essential for understanding why `hplance.c` does so much polling around simple register writes.

## `sources/bpf-next/drivers/net/ethernet/amd/mvme147.c`
Purpose/integration: Single-board MVME147 wrapper around generic `7990.h` LANCE support, with fixed onboard base addresses, boot-time MAC extraction, private DMA-buffer allocation (`__get_dma_pages` for 32 KiB), and board-level interrupt enable/disable via PCC registers. Like `hplance.c`, most packet/ring logic lives in the unseen generic 7990 code.
Risks/study notes: Probe allocates the 32 KiB shared buffer with `GFP_ATOMIC`, which is unusually restrictive for non-interrupt context and can fail unnecessarily; the design also assumes exactly one onboard device via a global pointer. The visible file is best read as platform glue that supplies memory, IRQ, endian, and register-access hooks to a shared LANCE implementation.
