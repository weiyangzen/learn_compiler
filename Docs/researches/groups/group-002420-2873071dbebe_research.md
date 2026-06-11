## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc_ct.c`
- Purpose: ASIC-specific IOC backend for CT and CT2 chips. It fills `struct bfa_ioc_hwif` vtables (`nw_hwif_ct`, `nw_hwif_ct2`) and implements BAR/register setup, firmware ownership, fail-sync, port mapping, interrupt mode, and PLL/memory bring-up.
- Important symbols: `bfa_ioc_ct_firmware_lock/unlock()` manage firmware use-count with hardware semaphores and reject mixed FW versions; `bfa_ioc_ct_reg_init()` / `bfa_ioc_ct2_reg_init()` populate `ioc->ioc_regs`; `bfa_ioc_ct_sync_*()` use `ioc_fail_sync` split into ack/req bitfields; `bfa_ioc_ct_pll_init()` and `bfa_ioc_ct2_pll_init()` perform low-level reset/PLL/NFC/MBIST sequences.
- Dependencies/integration: depends on `bfi.h` for IOC states and ASIC modes, and `bfi_reg.h` for raw register offsets/bitfields. Exported setters `bfa_nw_ioc_set_ct_hwif()` / `bfa_nw_ioc_set_ct2_hwif()` plug this file into generic IOC code.
- Risks: extensive hard-coded register sequencing and magic values, multiple `BUG_ON()` paths on inconsistent hardware state, and timing-sensitive `udelay()`/poll loops. Sync logic is subtle: stale per-function fail bits can trigger full IOC state reset.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.c`
- Purpose: host/firmware message-queue transport over DMA rings plus mailbox doorbells. It owns one command queue and one response queue, each driven by a small FSM.
- Important symbols: `cmdq_sm_*` and `rspq_sm_*` gate startup, posting, and doorbell pacing; `__cmd_copy()` writes variable-sized commands into the ring; `bfa_msgq_cmdq_ci_update()` drains pending commands when firmware advances CI; `bfa_msgq_rspq_pi_update()` dispatches responses by `msg_class`; `bfa_msgq_cmdq_copy_req/rsp()` handle firmware copy requests in `BFI_CMD_COPY_SZ` chunks.
- Dependencies/integration: wire format comes from `bfi.h` (`bfi_msgq_*`, `BFI_MC_MSGQ`), public state/layout from `bfa_msgq.h`, and mailbox/IOC lifecycle from `bfa_ioc.h`. `bfa_msgq_notify()` starts/stops the queues on IOC enable/disable/fail events.
- Risks/study notes: queue math assumes power-of-two depths, unknown/absent response handlers stop further response consumption, and callbacks are one-shot and cleared before invocation. Command-copy continuation depends on mailbox queue backpressure behavior.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.h`
- Purpose: public definitions for the message-queue module: queue sizes, index/free-count helpers, command entry wrapper, queue state, and attach/post/register APIs.
- Important symbols: `BFA_MSGQ_FREE_CNT` and `BFA_MSGQ_INDX_ADD` implement ring arithmetic; `struct bfa_msgq_cmd_entry` carries callback plus message metadata; `struct bfa_msgq_cmdq` and `struct bfa_msgq_rspq` embed FSM state, DMA addresses, mailbox commands, and response-handler tables.
- Dependencies/integration: includes `bfi.h` for the wire ABI and `bfa_ioc.h`/`bfa_cs.h` for IOC notification, DMA, wait counters, and list primitives. `bna_enet.c` uses `bfa_msgq_cmd_set()`, `bfa_msgq_cmd_post()`, and `bfa_msgq_regisr()`.
- Risks/study notes: macros rely on ring depth being a power of two. No explicit locking is exposed here, so users should treat queue operations as serialized by higher-level FSM/interrupt context.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi.h`
- Purpose: core firmware interface ABI shared across IOC, MSGQ, flash, and other modules. This is the protocol contract between driver and firmware.
- Important symbols/configuration: `struct bfi_mhdr` and `struct bfi_msgq_mhdr` are the two message header formats; `enum bfi_mclass` namespaces message classes; IOC-specific enums/structs define ASIC generation/mode, firmware image headers, heartbeat/control messages, and `enum bfi_ioc_state`; MSGQ and flash request/response structs define packed on-wire layouts.
- Dependencies/integration: consumed directly by `bfa_ioc_ct.c`, `bfa_msgq.c`, `bfi_cna.h`, `bfi_enet.h`, and `bna_enet.c`. Helpers like `bfi_h2i_set`, `bfi_i2h_set`, and `BFA_I2HM()` centralize opcode/header construction.
- Risks/study notes: ABI is extremely endian- and packing-sensitive. Mixing `bfi_mhdr` vs `bfi_msgq_mhdr` incorrectly would break firmware parsing, and many size constants (`BFI_MBMSG_SZ`, entry sizes, copy size) constrain higher-level logic.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_cna.h`
- Purpose: firmware ABI for CNA port control and CEE/DCBX/LLDP control-plane messages.
- Important symbols: port request/response enums and generic structs (`bfi_port_generic_req/rsp`, `bfi_port_get_stats_req`), plus CEE reset/get-config/get-stats messages and unions aggregating the H2I/I2H variants.
- Dependencies/integration: layers on `bfi.h` headers/address types and `bfa_defs_cna.h`. `bna_ioceth_init()` visibly attaches a CEE module elsewhere, so this header supplies that module’s wire types.
- Risks/study notes: all structs are packed and DMA-address carrying requests must match firmware endianness/layout exactly. The header is declarative only; behavior and validation live outside the visible subset.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_enet.h`
- Purpose: main Ethernet firmware ABI, covering datapath descriptors, ENET control messages, and statistics layouts.
- Important symbols/configuration: descriptor formats for Tx/Rx/CQ (`bfi_enet_txq_entry`, `bfi_enet_rxq_entry`, `bfi_enet_cq_entry`), queue/config structs (`bfi_enet_tx_cfg_req`, `bfi_enet_rx_cfg_req`), RSS/MAC/VLAN/pause/loopback/stats requests, and `enum bfi_enet_h2i_msgs` / `enum bfi_enet_i2h_msgs`. The file explicitly requires big-endian field writes.
- Dependencies/integration: uses `bfi_msgq_mhdr`, so these commands travel through `bfa_msgq`. `bna_enet.c` constructs and parses several of these messages directly: attr, pause, admin-up, loopback, and stats.
- Risks/study notes: fixed-size arrays and packed structs make this ABI brittle. `msg_id`, `enet_id`, `num_entries`, and manual `htons`/`htonl` handling are central to correct routing and sizing.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_reg.h`
- Purpose: raw register map and bit definitions for BR-series CT/CT2 ASICs.
- Important symbols/configuration: interrupt status/mask registers, semaphore/info registers, mailbox locations, PLL control bits, personality/port-map bits, halt/reset controls, CT2 NFC/WGN/CSI control, IOC state/use-count locations, and interrupt mask bitfields for CT and CT2.
- Dependencies/integration: this is the register vocabulary used by `bfa_ioc_ct.c` for IOC setup, failure sync, PLL init, and CT2 power-on, and by `bna_hw_defs.h` for interrupt-mask and doorbell macros.
- Risks/study notes: everything here is hardware-global and mostly numeric constants. Small mistakes in bit selection or using CT constants on CT2 paths would have wide impact and be difficult to debug.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna.h`
- Purpose: top-level driver header for the BNA subsystem. It exposes helpers, callbacks, and cross-module function prototypes used by the ENET/IOC path.
- Important symbols: DMA conversion helpers `BNA_SET_DMA_ADDR` / `BNA_GET_DMA_ADDR`, ring index/count macros, RX-mode bitmask helpers, callback-clearing macros, RID-to-object lookup macros, and `bna_mac_find()`. It also declares the public APIs for TX, RX, ENET, IOCETH, and BNAD callbacks.
- Dependencies/integration: bridges `bfa_ioc.h`, `bfi_enet.h`, and driver-local types from `bna_types.h`. `bna_enet.c` uses many of these macros and prototypes.
- Risks/study notes: macro-heavy API with side effects and implicit assumptions about pointer validity, queue depth, and single-threaded event handling. Good study path is to map each prototype here to its FSM owner in implementation files.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_enet.c`
- Purpose: control-plane implementation for ENET operation. It handles ENET firmware responses/AENs, ETHPORT/ENET/IOCETH state machines, message submission, stats retrieval, and resource initialization.
- Important symbols: `bna_msgq_rsp_handler()` routes `BFI_MC_ENET` responses by `msg_id`; ETHPORT FSM controls admin-up/loopback and link/port state; ENET FSM sequences pause config, MTU-triggered RX restart, and child stop/fail coordination; IOCETH FSM sequences IOC enable, ENET attribute query, ready/fail/disable transitions. `bna_bfi_stats_get_rsp()` endian-converts/scatters DMAed stats into software-visible storage.
- Dependencies/integration: built on `bna.h`, `bfa_msgq`, IOC callbacks, and `bfi_enet.h` request/response structs. `bna_ioceth_init()` wires IOC, CEE, flash, and MSGQ together, then registers `bna_msgq_rsp_handler()` for `BFI_MC_ENET`.
- Risks/study notes: this file is FSM-dense and race-sensitive. Several transitions intentionally avoid resending firmware commands after concurrent STOP/DOWN events, and stats unpacking assumes firmware packs only masked RX/TX entries contiguously. MTU reconfiguration here only restarts RX, so correctness depends on TX/RX modules outside the visible subset.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_hw_defs.h`
- Purpose: driver-side hardware definitions layered over `bfi_reg.h`, focused on interrupts, doorbells, queue formats, and default limits.
- Important symbols/configuration: default resource caps (`BFI_ENET_DEF_*`), `bna_reg_addr_init()` choosing CT vs CT2 register sets, interrupt classification/mask macros (`BNA_IS_MBOX_INTR`, `bna_mbox_intr_enable/disable`), interrupt status fetch/ack helpers, and doorbell builders for queue producer indices and interrupt blocks.
- Dependencies/integration: used by `bna_init()` through `bna_reg_addr_init()`, and intended for datapath/interrupt code that programs queue and interrupt block doorbells. Local descriptor structs mirror the firmware-visible layouts from `bfi_enet.h`.
- Risks/study notes: behavior is mostly encoded in macros with read/modify/write side effects. CT/CT2 differences are hidden behind setup macros, so debugging usually requires checking both selected register addresses and selected bit masks.
