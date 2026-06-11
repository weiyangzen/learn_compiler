## `sources/bpf-next/include/scsi/srp.h`
Defines the wire-format ABI for SRP (SCSI RDMA Protocol) IUs. Core symbols are opcode enums (`SRP_LOGIN_REQ`, `SRP_CMD`, `SRP_RSP`), descriptor format enums, task-management codes, and packed protocol structs such as `srp_login_req`, `srp_cmd`, `srp_rsp`, and `srp_aer_req`. It depends on `<linux/types.h>` and `struct scsi_lun` from `<scsi/scsi.h>`.

Integration role is protocol serialization/deserialization for SRP initiator/target drivers. The packed/aligned descriptors (`srp_indirect_buf`, packed `tag` fields in responses) are ABI-critical and reflect exact standard offsets. Risk points are endianness (`__be*`), flexible-array payload parsing, and layout sensitivity on 64-bit builds. Study note: the comments explicitly document why several structs must be packed, which is the main correctness constraint here.

## `sources/bpf-next/include/scsi/viosrp.h`
Adds IBM virtual-I/O SRP transport definitions on top of generic SRP by including `<scsi/srp.h>`. Main symbols are `union srp_iu`, CRQ header/format/status enums, `struct viosrp_crq`, MAD message structs (`viosrp_empty_iu`, `viosrp_capabilities`), and the top-level `union viosrp_iu`.

Its role is a compatibility-preserving transport ABI between partitions on IBM systems, combining standard SRP IUs with CRQ/MAD framing. Risks are strict binary compatibility, fixed IU sizes (`SRP_MAX_IU_LEN`), and mixed message families in unions. Study note: this header is protocol-architecture surface, not helper logic; nearly every field is part of cross-OS interoperability.

## `sources/bpf-next/include/soc/amlogic/meson_ddr_pmu.h`
Declares the hardware abstraction for an Amlogic DDR PMU/bandwidth monitor. Important symbols are channel/counter IDs, `struct dmc_counter`, `struct dmc_hw_info` with ops callbacks, `struct dmc_info`, and create/remove entry points for the platform device.

Dependencies are implicit kernel core types like `u64`, `struct attribute`, and `struct platform_device`. Integration role is a per-SoC backend contract: platform code fills `dmc_hw_info`, while common PMU code uses callbacks to enable monitoring, bind AXI filters, and fetch counters. Risks are mismatch between `MAX_CHANNEL_NUM`, `chann_nr`, and IRQ/counter semantics, plus opaque forward-declared `struct dmc_info` ownership rules. Study note: this is a narrow driver-internal interface, not a user ABI.

## `sources/bpf-next/include/soc/arc/arc_aux.h`
Provides ARC auxiliary-register access primitives. Under `CONFIG_ARC`, `read_aux_reg`/`write_aux_reg` map to ARC builtins; otherwise stubbed helpers allow cross-build compilation. `READ_BCR` and `WRITE_AUX` macros add size-checked typed access by copying through an `unsigned int`.

Integration role is low-level CPU register access used by ARC SoC support headers. Risks are macro-based type punning, size assumptions, and the deliberate link-time failure path via `bogus_undefined()` when sizes do not match. Study note: this header is mostly portability glue so higher-level ARC headers can compile on non-ARC configs.

## `sources/bpf-next/include/soc/arc/mcip.h`
Defines ARC MCIP/ARConnect register numbers, command encodings, BCR layouts, and small helpers to issue commands via auxiliary registers. Key pieces are `struct mcip_cmd`, `struct mcip_bcr`, `struct mcip_idu_bcr`, `mcip_idu_bcr_to_nr_irqs()`, and the inline helpers `__mcip_cmd*()`.

It depends on `arc_aux.h` for the actual register I/O. Integration role is the command path for inter-core interrupts, semaphores, debug controls, GFRC, and IDU programming. Risks are bitfield layout dependence on endianness and the requirement that callers serialize `__mcip_cmd_data()` sequences. Study note: command programming is split between `MCIP_WDATA` and `MCIP_CMD`, which is the key operational pattern.

## `sources/bpf-next/include/soc/arc/timers.h`
Declares ARC timer auxiliary register numbers, control bits, `ARC_TIMERN_MAX`, and the timer BCR layout `struct bcr_timer`. It depends on `arc_aux.h` for low-level access.

Integration role is a minimal register-definition header for ARC timer/RTC probing and programming. Risks are bitfield layout portability and the fact that this header exposes only raw register constants, so correctness depends on users applying the right aux access and masking. Study note: the BCR tells whether timer0/timer1/RTC/RTSC exist, which likely gates feature probing elsewhere.

## `sources/bpf-next/include/soc/at91/at91sam9_ddrsdr.h`
Pure register-definition header for the AT91 DDR/SDR SDRAM controller. It enumerates register offsets (`MR`, `RTR`, `CR`, `T0PR`, `LPR`, `MDR`, etc.) and detailed bitfield masks/encodings for memory geometry, timings, power states, DLL, and write protection.

Its integration role is board init and memory-controller programming. There are no functions; consumers build register values from the macros. Risks are heavy SoC-specific overlap in encodings (`NC_*` differ between SDR and DDR use), plus many `[SAM9 Only]` fields that must not be applied blindly across parts. Study note: this is configuration-source material for low-level DDR bring-up.

## `sources/bpf-next/include/soc/at91/at91sam9_sdramc.h`
Equivalent style header for the older AT91 SDRAMC. It defines offsets (`MR`, `TR`, `CR`, `LPR`, `IER/IDR/IMR/ISR`, `MDR`) plus geometry, CAS, bank count, bus width, timing, and low-power mode masks.

Integration role is raw SDRAM controller programming for SDR-only devices. Compared with `at91sam9_ddrsdr.h`, this is simpler and has interrupt/status definitions (`AT91_SDRAMC_RES`). Risk is confusing the two controllers: similarly named fields exist but are not interchangeable. Study note: this header is a good boundary marker between SDRAMC and DDRSDRC hardware generations.

## `sources/bpf-next/include/soc/at91/atmel-secumod.h`
Very small header exposing the Atmel security module `RAMRDY` register offset and ready bit. It uses `BIT(0)`.

Integration role is polling/feature gating around secure RAM readiness. Risk is minimal; the only visible dependency is that includers must already have `BIT()` available. Study note: this file is intentionally tiny and likely consumed by a single driver or init path.

## `sources/bpf-next/include/soc/at91/atmel-sfr.h`
Defines Atmel SFR register offsets and field macros for DDR/EBI config, OHCI interrupt config/status, UTMI trim/swap, light sleep, I2S clock select, and write protection. Important helpers include `AT91_SFR_CCFG_EBI_CSA(cs, val)`, multiple `BIT()`/`GENMASK()` field definitions, and `AT91_OHCIICR_USB_SUSPEND`.

Integration role is centralized raw SFR programming used by multiple subsystems. Risks are register aliasing (`AT91_SFR_DDRCFG` and `AT91_SFR_CCFG_EBICSA` both at `0x04`) and SoC-specific interpretation of shared offsets. Study note: callers must know which chip variant is behind the syscon/regmap.

## `sources/bpf-next/include/soc/at91/atmel_tcb.h`
Large interface for Atmel Timer/Counter Blocks. It defines `struct atmel_tcb_config`, `struct atmel_tc`, exported `atmel_tc_divisors`, and an extensive register/mask set for block-wide controls, per-channel mode, waveform/capture behavior, counters, and interrupts.

Dependencies include kernel list/clock/platform types. Integration role is shared infrastructure for drivers that request a TC block by logical ID and then manipulate channels via the published register model. Risks are silicon-specific timer clock semantics, shared IRQ/clock resources across channels, and the many overloaded bit meanings between capture and waveform mode. Study note: the comments are valuable; they explain allocation and multiplexing expectations better than the macros alone.

## `sources/bpf-next/include/soc/at91/sama7-ddr.h`
Register-definition header for SAMA7 DDR3 PHY and UDDRC. It provides offsets and bit masks for PHY init/status/DLL/power-down signals and controller power/self-refresh/software-programming state (`UDDRC_STAT`, `PWRCTL`, `SWCTRL`, `SWSTAT`, `PCTRL_n`).

Integration role is modern DDR bring-up and low-power sequencing for SAMA7. Risks are dual-block coordination: callers must program PHY and controller consistently and respect status handshakes (`PGSR_IDONE`, `SW_DONE_ACK`). Study note: this header captures sequencing landmarks rather than complete controller programming.

## `sources/bpf-next/include/soc/at91/sama7-sfrbu.h`
Defines SAMA7 backup-unit SFR offsets and bits under `CONFIG_SOC_SAMA7`. Main symbols are `AT91_SFRBU_PSWBU` fields and `AT91_FRBU_DDRPWR` state. The write key `AT91_SFRBU_PSWBU_PSWKEY` is explicit.

Integration role is backup power-switch and DDR power-state control. Risks are config-guarded visibility and the likely typo/inconsistency in the `AT91_FRBU_*` prefix versus `SFRBU`, which is worth verifying in users. Study note: write-key semantics suggest this block is safety-sensitive.

## `sources/bpf-next/include/soc/bcm2835/raspberrypi-firmware.h`
Public interface to Raspberry Pi mailbox/property firmware services. It defines property status values, property tag header ABI, a large enum of firmware tags, clock IDs, `struct rpi_firmware_clk_rate_request`, and conditionally available APIs like `rpi_firmware_property()` and `rpi_firmware_get()` with stubs when disabled.

Dependencies include DT and Linux type headers. Integration role is the firmware RPC boundary used by drivers needing clocks, power, framebuffer, GPIO, OTP, or reboot/display notifications. Risks are strict little-endian packed payload formatting, large tag-space maintenance, and feature absence when `CONFIG_RASPBERRYPI_FIRMWARE` is off. Study note: the stub behavior is intentional API design; callers must handle `-ENOSYS` and `NULL`.

## `sources/bpf-next/include/soc/canaan/k210-sysctl.h`
Provides register offsets for the Kendryte K210 system controller and one early-init prototype, `k210_clk_early_init(void __iomem *regs)`. Offsets cover PLLs, clock selects/enables, resets, thresholds, DMA selectors, and IO power mode.

Integration role is foundational clock/reset/sysctl programming during very early bring-up. Risks are that only offsets are provided, with no field masks here, so consumers depend on matching implementation details elsewhere. Study note: the comment says values are sourced from the vendor SDK, which is relevant when checking hardware naming/accuracy.

## `sources/bpf-next/include/soc/fsl/bman.h`
High-level API for Freescale/NXP BMan buffer pools plus the low-level `struct bm_buffer` wire/storage layout. Important helpers reconstruct/store 48-bit buffer addresses and BPIDs (`bm_buf_addr`, `bm_buffer_set64`, `bm_buffer_set_bpid`); management APIs include `bman_new_pool`, `bman_release`, `bman_acquire`, and probe-state queries.

Integration role is the software facade over BMan hardware pools. Risks are partial-width addressing (48-bit), endian conversion, and pool/ring liveness errors surfaced as timeout or negative return codes. Study note: this header mixes exact hardware descriptor format with a driver-facing resource API.

## `sources/bpf-next/include/soc/fsl/caam-blob.h`
Declares the CAAM blob/protected-key interface. Core constants describe blob overhead and supported algorithms; `struct caam_pkey_info` is a packed protected-key header, and `struct caam_blob_info` bundles input/output DMAable buffers and key modifier. Public APIs are init/exit/process plus inline size-checking wrappers `caam_encap_blob()` and `caam_decap_blob()`.

Integration role is secure key wrapping/unwrapping via CAAM. Risks are buffer sizing correctness, DMAability requirements, and packed/flexible-array parsing of `caam_pkey_info`. Study note: the inline wrappers encode the key size invariants, so they are a useful summary of the ABI contract.

## `sources/bpf-next/include/soc/fsl/cpm.h`
Shared CPM/QE header for parameter RAM layouts, USB controller layout, function-code bits, CPM opcodes, buffer descriptors, BD status flags for multiple protocols, and a small API (`cpm_command`, `cpm2_gpiochip_add32`). It also includes `<soc/fsl/qe/qe.h>`, making it part of the broader QE/CPM stack.

Integration role is common low-level descriptor/register vocabulary reused across CPM and QE drivers. Risks include protocol-overloaded BD flag meanings, CPM1 vs non-CPM1 differences, packed layout dependencies, and a circular include relationship with QE headers that works only because most usage is declarations/macros. Study note: many later QE/UCC headers build directly on these BD and function-code definitions.

## `sources/bpf-next/include/soc/fsl/dcp.h`
Tiny definition header for NXP DCP protected AES key slot handles intended for `crypto_skcipher_setkey()`. It provides symbolic slot IDs and the special `UNIQUE`/`OTP` selectors.

Integration role is a narrow crypto-driver contract. Risk is low; the main caveat is that the constants are semantic handles, not actual key bytes. Study note: `DCP_PAES_KEYSIZE` being `1` strongly implies callers pass an encoded selector rather than a normal AES key buffer.

## `sources/bpf-next/include/soc/fsl/dpaa2-fd.h`
Defines the DPAA2 Frame Descriptor, scatter-gather entry, and frame-list entry ABIs plus a comprehensive accessor layer. Main symbols are `struct dpaa2_fd`, `struct dpaa2_sg_entry`, `struct dpaa2_fl_entry`, format enums, mask/shift constants, and many inline get/set helpers that handle little-endian fields and packed bitfields.

Integration role is core datapath descriptor manipulation for DPAA2 enqueue/dequeue APIs. Risks are endianness, short-length flag handling, and silent corruption if callers modify raw fields instead of using helpers. Study note: this header is a descriptor API, not just a struct dump; the helpers define the intended usage model.

## `sources/bpf-next/include/soc/fsl/dpaa2-global.h`
Describes DPAA2 dequeue result/SCN layout via `struct dpaa2_dq` and provides inline parsers for flags, sequence numbers, queue IDs, counts, FQD context, embedded FDs, and congestion SCN state. It depends on `dpaa2-fd.h`.

Integration role is the receive/notification side companion to `dpaa2-fd.h`. Risks are union-based view selection and the fact that some fields are valid only when particular status bits are set (`VALIDFRAME`, `ODPVALID`). Study note: one comment line has a stray leading `i`, but the code intent is clear.

## `sources/bpf-next/include/soc/fsl/dpaa2-io.h`
Public API for the DPAA2 DPIO service. Defines `struct dpaa2_io_desc`, `struct dpaa2_io_notification_ctx`, and prototypes for portal creation/destruction, IRQ handling, registration/rearm, pull/enqueue/release/acquire, result-store management, queue/buffer counts, and IRQ coalescing/adaptive tuning.

Dependencies are the DPAA2 FD/global headers and IRQ types. Integration role is the operational control plane for drivers using DPIO portals. Risks are CPU affinity semantics (`DPAA2_IO_ANY_CPU`), notification rearm correctness, and lifetime coupling between `dpaa2_io`, stores, and registered callbacks. Study note: this header is API-heavy; most behavior is contract rather than implementation detail.

## `sources/bpf-next/include/soc/fsl/qe/immap_qe.h`
Massive packed memory-map description of the QUICC Engine block. It defines register-layout structs for I-RAM, interrupt controller, communications processor, mux, timers, BRG, SPI, SI, USB, MCC, UCC slow/fast, UPC, SDMA, debug, RISC special registers, and the full `struct qe_immap`, plus `qe_immr`.

Integration role is the binary memory map used by QE drivers for MMIO access. Risks are absolute dependence on exact packing and reserved-byte placement; any layout drift would break hardware access. Study note: this is a hardware map, not an API, so the comments and offsets matter more than abstraction.

## `sources/bpf-next/include/soc/fsl/qe/qe.h`
Central QE public header. It defines clock enums, MURAM allocation APIs, PIO/pinmux interfaces, command issuing, firmware format (`struct qe_firmware`), firmware upload/query, QE buffer descriptor format, many QE register bit macros, and utility helpers for endian MMIO bit manipulation.

Dependencies span CPM, the QE memory map, OF, genalloc, and spinlocks. Integration role is the top-level common interface for QE subsystems, from firmware and MURAM to BRG, pinmux, and command transport. Risks are breadth and config-dependent stubs (`-ENOSYS`/`NULL`), plus a large amount of hardware ABI embedded in packed structs and magic command encodings. Study note: this is the hub header for the entire QE family.

## `sources/bpf-next/include/soc/fsl/qe/qe_tdm.h`
Specialized QE TDM support header. It defines SI RAM entry encodings, SI mode-register fields, enums for TX/RX timeslot, T1/E1 framing, internal loopback vs normal mode, and the configuration/state structs `si_mode_info`, `ucc_tdm_info`, and `ucc_tdm`. Public APIs are `ucc_of_parse_tdm()` and `ucc_tdm_init()`.

It depends on QE/UCC/UCC-fast headers. Integration role is configuring UCC fast ports for TDM over SI/TDM timeslots. Risks are timeslot-mask correctness and the coordination between SI RAM, sync routing, and UCC fast settings. Study note: this header sits above raw QE registers but below any telephony/audio subsystem policy.

## `sources/bpf-next/include/soc/fsl/qe/qmc.h`
Public management API for QE QMC channels. It exposes phandle lookup helpers, channel lifetime (`get`/`put`), mode/info queries, timeslot mask get/set, parameter programming (`struct qmc_chan_param`), async write/read submission with completion callbacks, and start/stop/reset control.

Integration role is the client-facing abstraction for QMC channels, hiding lower-level QE/UCC details. Risks are callback lifetime management, DMA buffer ownership, and mode-specific semantics for read completion flags (only meaningful in HDLC mode). Study note: the header is deliberately opaque about `struct qmc_chan`, signaling a managed object model.

## `sources/bpf-next/include/soc/fsl/qe/ucc.h`
Small common UCC control header. It defines `enum ucc_speed_type`, prototypes for setting UCC type, muxing clocks/sync, and toggling grant/TSA/breakpoint bits, plus tiny inline wrappers for individual mux features.

Integration role is a shared control layer used by both UCC fast and slow users. Risks are mostly routing correctness: wrong QE mux programming can miswire clocks/syncs across ports. Study note: this file is intentionally thin; most substantive configuration lives in `ucc_fast.h` and `ucc_slow.h`.

## `sources/bpf-next/include/soc/fsl/qe/ucc_fast.h`
Defines fast-UCC status bits, alignment rules, protocol/encoding/diagnostic enums, configuration struct `ucc_fast_info`, runtime state `ucc_fast_private`, and the main lifecycle/control API (`ucc_fast_init/free/enable/disable/irq/transmit_on_demand`, dump helpers, QE subblock query).

Integration role is the driver-facing abstraction for fast UCC channels, especially Ethernet/HDLC/POS/TDM-like use cases. Risks are complex parameter interactions, alignment/FIFO sizing constraints, and BD status interpretation. Study note: the config struct is effectively the contract surface for fast-UCC instantiation.

## `sources/bpf-next/include/soc/fsl/qe/ucc_slow.h`
Parallel to `ucc_fast.h` but for slow UCCs. It defines BD status bits, alignment/PRAM sizing rules, slow-channel mode/CRC/oversampling/encoding/diagnostic enums, config `ucc_slow_info`, runtime `ucc_slow_private`, and lifecycle/control APIs such as `ucc_slow_init`, enable/disable, graceful/forced stop, and restart.

Integration role is serial-oriented QE channels such as UART/BISYNC/QMC-style use. Risks are heavy flag overloading in BD status words and dependence on MURAM-resident PRAM/BD rings. Study note: the `protocol` field in `ucc_slow_info` ties this header back to QE command protocol values rather than inventing new ones.

## `sources/bpf-next/include/soc/fsl/qman.h`
Very large public QMan API and hardware-format header. It defines portal interrupt sources, frame descriptors (`struct qm_fd`), SG entries, dequeue/message ring entries, FQD/CGR structures and helpers, frame queue/congestion group objects, callback types, volatile dequeue encodings, query result layouts, and a broad set of management APIs for portals, FQs, pools, CGRs, probe state, and IRQ coalescing.

Integration role is the central software interface to QMan portals and scheduling/queueing hardware. Risks are substantial: mixed raw hardware formats and high-level stateful APIs, many bitfield-packed structures, config/state machine requirements on FQs, and CPU-affine portal rules. Study note: the long comments around FQ lifecycle and context stashing are essential to understanding correct usage.

## `sources/bpf-next/include/soc/imx/cpu.h`
Simple i.MX/Vybrid CPU-type ID definitions and external declaration of `__mxc_cpu_type`. It provides symbolic constants for many SoCs and revisions encoded as integer IDs.

Integration role is SoC identification in common i.MX code. Risk is low, limited to interpretation of virtual IDs like `MXC_CPU_IMX6ULZ`. Study note: this is a pure ID table, not revision logic.

## `sources/bpf-next/include/soc/imx/cpuidle.h`
Tiny config-gated declaration wrapper for two i.MX6Q cpuidle hooks: `imx6q_cpuidle_fec_irqs_used()` and `_unused()`, with no-op stubs when unsupported.

Integration role is optional coordination between FEC IRQ use and cpuidle policy. Risk is minimal; the primary concern is callers assuming functionality when it may compile to no-ops. Study note: this is a classic lightweight feature hook header.

## `sources/bpf-next/include/soc/imx/revision.h`
Defines common i.MX silicon revision constants and declares revision query functions for several SoCs plus generic `imx_get_soc_revision()` and `imx_print_silicon_rev()`.

Integration role is SoC revision detection/reporting. Risks are mainly caller-side interpretation of `IMX_CHIP_REVISION_UNKNOWN`. Study note: the numeric encoding is consistent (`major.minor` packed as hex), making it easy to compare revisions in code.

## `sources/bpf-next/include/soc/mediatek/smi.h`
Config-gated MediaTek SMI/IOMMU support header. Under `CONFIG_MTK_SMI` it defines ATF command IDs, the per-port enable macro `MTK_SMI_MMU_EN(port)`, and `struct mtk_smi_larb_iommu` with device pointer, MMU bitmask, and bank mapping array.

Integration role is communication/config data for SMI larb/IOMMU setup. Risks are config-dependent visibility and fixed-size `bank[32]` assumptions. Study note: this is a narrow support header rather than a full API surface.

## `sources/bpf-next/include/soc/microchip/mpfs.h`
Defines message/response structs for the PolarFire SoC system controller (`mpfs_mss_msg`, `mpfs_mss_response`) and config-gated APIs for blocking mailbox transactions, controller lookup, flash lookup, and reset-controller registration.

Dependencies include OF, regmap, and implied MTD types. Integration role is cross-subsystem access to the MPFS system controller and mailbox protocol. Risks are conditional API availability and opaque ownership of `struct mpfs_sys_controller`; callers must also supply valid response/data buffers. Study note: message fields like `mbox_offset`/`resp_offset` indicate a shared-memory mailbox layout, not just a command ID protocol.

## `sources/bpf-next/include/soc/mscc/ocelot.h`
Extremely broad public header for the Ocelot switch family. It documents PGID semantics, defines many target/register/regfield enums, core structs (`ocelot_ops`, `ocelot_port`, `ocelot`, policer/mirror/MM/PTP support structs), register access macros, and a large API surface covering I/O, packet injection/extraction, initialization, statistics, VLAN/FDB/MDB/bridge/LAG operations, timestamping, policers, mirroring, flower offload, devlink shared buffers, phylink, MAC table operations, PSFP, MRP, and PLL init.

Dependencies span regmap, DSA, PTP, ethtool, switchdev, phylink, and more. Integration role is the main hardware-abstraction and feature-integration header for Ocelot-based switch drivers. Risks are high complexity, feature cross-coupling inside `struct ocelot`, and strong dependence on the register map/enums matching hardware-specific `map` tables. Study note: this file mixes architecture documentation, object model, and operational API; the opening PGID commentary is especially important for understanding forwarding behavior.
