## `sources/bpf-next/drivers/net/fddi/skfp/h/supern_2.h`
Purpose: master hardware definition header for the AMD Supernet II/III FDDI chipset, covering FORMAC(+), PLC, optional Motorola ELM/Quad-ELM, descriptor formats, register maps, bitfields, timing constants, and board-side request encodings.

- Important symbols: `union rx_descr`, `union tx_descr`, `union tx_pointer`, `struct tx_queue`; descriptor status masks like `RD_S_*`, `TD_C_*`, `RX_*`; FORMAC register addresses `FM_*`; PLC register addresses `PL_*`; command opcodes `FM_I*`; timing/BIST constants `TP_*`, `PLC_*_BIST`.
- Configuration gates: `PCI` implies `SUPERNET_3`; layout and available registers change under `SUPERNET_3`, `MOT_ELM`, `LITTLE_ENDIAN`, `TAG_MODE`-adjacent usage. Several comments explicitly note Supernet II vs III semantic differences.
- Dependencies: relies on kernel/basic integer typedefs supplied elsewhere (`u_long`, `u_short`, `u_char`), and on code that maps these symbolic offsets onto actual MMIO/PIO accesses.
- Integration role: this is the ABI contract between driver logic and hardware. All transmit/receive ring setup, interrupt decoding, PLC/PCM control, and MAC configuration in later C files use these constants directly.
- Risks: many bitfields are endianness-sensitive; some symbols alias to different meanings on Supernet III; comments note documentation inconsistencies (`ST2L` bit order) and hidden registers. Any mismatch between bitfield layout and raw mask usage would be catastrophic.
- Study notes: track three clusters separately: descriptor words, FORMAC registers, PLC registers. The receive/transmit descriptor masks here are directly consumed in `hwmtm.c`; PLC bits are central in `pcmplc.c`.

## `sources/bpf-next/drivers/net/fddi/skfp/h/targethw.h`
Purpose: hardware-facing adapter state definition for this driver port, combining generic SMT/HWM state with OS/bus-specific fields.

- Important symbols: `struct s_smt_hw` is the core object; it holds I/O base `iop`, IRQ/DMA/EPROM info, PCI-only fields (`slot`, `pci_handle`, `phys_mem_addr`, `hw_state`, `hw_is_64bit`), timer bookkeeping, FDDI addresses, MAC parameters/counters, and embedded `struct s_smt_fp fp`.
- Configuration gates: `PCI`, `TAG_MODE`, `MULT_OEM`, `SYNC`. `STARTED`/`STOPPED` are defined only in the PCI section and are used by runtime logic like descriptor repair/clear paths.
- Dependencies: includes `skfbi.h` plus either `fplus.h` or `fplustm.h`; assumes definitions of `struct fddi_addr`, `struct mac_parameter`, `struct mac_counter`, `struct s_smt_fp`.
- Integration role: this is the hardware sub-structure hanging off the broader SMT context (`smc->hw`). Runtime code in `hwmtm.c`, `hwt.c`, and PCM/PLC control accesses these members extensively.
- Risks: structure shape depends heavily on preprocessor configuration, so cross-file expectations must match build flags exactly. `HW_PTR` defaults to `void __iomem *`, so misuse as plain host memory would be unsafe.
- Study notes: map `smc->hw.*` references in C files back to this struct first; it is the anchor for register access state, queues, MAC parameters, and timer state.

## `sources/bpf-next/drivers/net/fddi/skfp/h/targetos.h`
Purpose: Linux-specific OS adaptation header, defining PCI/FDDI compatibility constants, address macros, ioctl interface, and per-adapter OS-private state.

- Important symbols: `ADDR(a)` MMIO/PIO address calculation macro; `struct s_smt_os` / `skfddi_priv`; ioctl payload `struct s_skfp_ioctl`; private ioctl commands `SKFP_GET_STATS`, `SKFP_CLR_STATS`; queue and buffer limits like `MAX_TX_QUEUE_LEN`, `MAX_FRAME_SIZE`.
- Configuration: `MEM_MAPPED_IO` changes `ADDR(a)` from simple pointer arithmetic to a banked PIO sequence using `B0_RAP`. `PCI` enables `NDD_TRACE`.
- Dependencies: Linux headers `asm/io.h`, `linux/netdevice.h`, `linux/fddidevice.h`, `linux/skbuff.h`, `linux/pci.h`, plus local `hwmtm.h`. It also redefines some FDDI/PCI constants that comments say should live in kernel headers.
- Integration role: bridges generic SMT/HWM code to Linux driver data: `net_device`, `pci_dev`, DMA-shared memory, skb queueing, local fallback RX buffer, spinlock, and embedded `struct hw_modul hwm`.
- Risks: `struct pci_dev pdev` is embedded by value, not as a pointer; that is unusual and any copy/lifetime assumptions must match the rest of the driver. `ADDR(a)` has side effects in non-MMIO mode, so callers must avoid repeated evaluation patterns.
- Study notes: pair this with `targethw.h`: `smc->os.*` lives here, `smc->hw.*` there. `hwmtm.c` depends on both sides through `smc`.

## `sources/bpf-next/drivers/net/fddi/skfp/h/types.h`
Purpose: minimal portability/type/access shim for this driver subset.

- Important symbols: `_packed`, `far`, `_far` compatibility macros; register I/O wrappers `inp`, `inpw`, `inpd`, `outp`, `outpw`, `outpd`.
- Dependencies: `linux/types.h` and implicit `ioread*`/`iowrite*` availability from included kernel I/O headers elsewhere.
- Integration role: nearly every C file includes this first; it standardizes the old driver’s DOS/NDIS-style vocabulary onto Linux kernel primitives.
- Risks: `_packed` is defined empty here, so any actual packing requirement must be handled elsewhere. The `far` compatibility macros are purely syntactic and can hide legacy assumptions.
- Study notes: treat this as a compatibility veneer rather than a standalone type model; the real semantics come from Linux MMIO helpers and the downstream structs.

## `sources/bpf-next/drivers/net/fddi/skfp/hwmtm.c`
Purpose: hardware module transmit/receive engine for descriptor rings, BMU interaction, interrupt service, SMT mbuf pooling, and LAN/SMT data-path crossover.

- Important symbols/functions: `mac_drv_init`, `init_driver_fplus`, `init_fddi_driver`, `fddi_isr`, `process_receive`, `hwm_rx_frag`, `hwm_tx_init`, `hwm_tx_frag`, `mac_drv_clear_rx_queue`, `mac_drv_clear_tx_queue`, `mac_drv_repair_descr`, plus internal ring helpers `init_descr_ring`, `repair_txd_ring`, `repair_rxd_ring`.
- Dependencies: heavy use of `supern_2.h` descriptor/register definitions, `smc->hw.fp` queue state, `ADDR()/outpd()/inpw()`, DMA hooks (`mac_drv_virt2phys`, `dma_master`, `dma_complete`), OS callbacks (`mac_drv_rx_complete`, `mac_drv_tx_complete`, `mac_drv_clear_rxd`, `mac_drv_requeue_rxd`), and SMT callbacks (`smt_received_pack`, `ev_dispatcher`).
- Integration role: this is the core dataplane implementation. It allocates descriptor memory, initializes BMU rings, services receive/transmit interrupts, validates and classifies frames, hands LLC frames to OS callbacks, and loops SMT/NSA/BEACON traffic into SMT or LLC paths depending on mode flags.
- Key behavior: receive path parses fragment chains, checks BMU status bits, rejects self-sent frames via source address comparison, distinguishes LLC vs SMT/NSA/BEACON by `rfsw` and FC byte, and either completes to OS or requeues descriptors. Transmit path supports both LAN TX and local SMT loopback in the same frame.
- Risks: very stateful ring accounting (`tx_free/used`, `rx_free/used`, `curr_get/put`) with many compile-time variants. Error recovery explicitly patches OWN bits and restarts BMUs. The receive path mixes raw descriptor status masks from multiple naming schemes (`RX_*`, `RD_S_*`) and depends on exact hardware errata handling.
- Study notes: follow one descriptor lifecycle end-to-end: `init_*_ring` -> `hwm_*_frag` -> interrupt -> `process_receive`/`mac_drv_clear_txd` -> OS callback or requeue. The comments document several hardware bugs and are worth reading alongside the code.

## `sources/bpf-next/drivers/net/fddi/skfp/hwt.c`
Purpose: low-level timer driver for the board timer (82C54-family), exposing start/stop/read/wait helpers in SMT time units.

- Important symbols/functions: `hwt_start`, `hwt_stop`, `hwt_init`, `hwt_restart`, `hwt_read`; PCI-only `hwt_quick_read`, `hwt_wait_time`; `HWT_MAX`.
- Dependencies: uses `ADDR()`, board timer register symbols like `B2_TI_INI`, `B2_TI_CRTL`, `B2_TI_VAL`, timer control bits `TIM_START`, `TIM_STOP`, `TIM_CL_IRQ`, and interrupt source `GET_ISR()/IS_TIMINT`.
- Integration role: maintains `smc->hw.t_start`, `t_stop`, `timer_activ`, giving the higher SMT timer layer a hardware-backed elapsed-time source.
- Risks: unit conversions are implicit and mixed: comments say 16us units for public API, while PCI quick-read path exposes 80ns units. `hwt_wait_time` busy-waits and assumes timer progress semantics from repeated hardware reads.
- Study notes: `hwt_read` stops the timer before reading and handles expiry/wrap by consulting both current count and interrupt status; that behavior matters if higher layers expect monotonic elapsed time.

## `sources/bpf-next/drivers/net/fddi/skfp/pcmplc.c`
Purpose: Physical Connection Management state machine plus PLC programming/interrupt handling, including link confidence test, line-state signaling, link error monitor, and port MIB maintenance.

- Important symbols/functions: public `pcm_init`, `pcm`, `init_plc` (compat stub), `sm_pm_get_ls`, `plc_config_mux`, `pcm_status_twisted`, `pcm_status_state`, `pcm_rooted_station`, `plc_irq`; core internals `pcm_fsm`, `plc_init`, `plc_go_state`, `plc_send_bits`, `pc_rcode_actions`, `pc_tcode_actions`, `lem_evaluate`, `lem_check_lct`, `sm_ph_lem_start/stop`.
- Dependencies: uses `supern_2.h` PLC register map and bit definitions, SMT timers (`smt_timer_start/stop`), event queue (`queue_event`), ECM/CFM hooks, MIB structures in `smc->mib`, and build options like `SUPERNET_3`, `MOT_ELM`, `CONCENTRATOR`.
- Integration role: owns PHY-side state transitions from OFF/BREAK/TRACE through SIGNAL/JOIN/ACTIVE/MAINT, configures PLC registers accordingly, and translates PLC interrupts into PCM/ECM events.
- Key behavior: `pcm_fsm` mixes software state with hardware-assisted PLC sequencing; signaling bits 0-9 encode neighbor type, accept/reject, LCT mode, loop/MAC intent; LEM is used both during LCT and during active monitoring.
- Risks: dense state/event logic with many side effects on MIB, timers, queueing, and hardware registers. Several hardware-specific workarounds exist, especially around PLC-S/Supernet III signaling and elasticity-buffer errors. Correctness depends on synchronized interpretation of `phy->t_val[]`, `r_val[]`, `p_state`, and PLC IRQ ordering.
- Study notes: read in three passes: `pcm_init` and `plc_init` setup, `pcm_fsm` transitions, then `plc_irq` event injection. The helper tables/constants (`pltm`, interrupt masks, state/event names) are a useful map.

## `sources/bpf-next/drivers/net/fddi/skfp/pmf.c`
Purpose: Parameter Management Frame GET/SET processing for SMT 7.2, translating on-wire parameters to internal MIB fields and actions.

- Important symbols/functions: `smt_pmf_received_pack`, `smt_build_pmf_response`, `smt_authorize`, `smt_check_set_count`, `smt_add_para`, `smt_set_para`, `smt_get_ptab`; central metadata table `p_tab[]`.
- Dependencies: SMT wire structs (`smt_header`, `smt_para`, specific parameter structs), MIB layouts (`struct fddi_mib*`), event/action hooks (`queue_event`, `smt_action`, `smt_set_mac_opvalues`, `ess_para_change`, `rtm_set_timer`), and local/private features guarded by `ESS`, `SBA`, `SLIM_SMT`, `CONCENTRATOR`.
- Integration role: acts as the control-plane serializer/deserializer between external SMT PMF traffic and the driver’s internal MIB/state machines. It also enforces authorization, set-count matching, parameter access rights, range validation, and action dispatch.
- Key behavior: `p_tab[]` defines parameter number, access mode, MIB offset, and an ad hoc format string for marshaling. `smt_add_para` builds replies from MIB or synthesized condition/event structs; `smt_set_para` validates and applies updates, sometimes queueing reconnects or state-machine events.
- Risks: the custom `p_swap` mini-language is powerful but fragile; encoding/decoding logic depends on exact format strings and endian handling. There are many special cases, private extensions, and parameter-specific side effects. Bad table entries would silently corrupt protocol handling.
- Study notes: start with `p_tab[]`, then compare `smt_add_para` vs `smt_set_para` for one parameter family. Group/index handling for MAC/PATH/PORT parameters is central to understanding request expansion.

## `sources/bpf-next/drivers/net/fddi/skfp/queue.c`
Purpose: simple event queue implementation for dispatching SMT subsystem events and timer expirations.

- Important symbols/functions: `ev_init`, `queue_event`, `timer_event`, `ev_dispatcher`, `smt_online`.
- Dependencies: `smc->q.ev_queue/ev_get/ev_put` storage, event class constants (`EVENT_ECM`, `EVENT_CFM`, `EVENT_RMT`, `EVENT_SMT`, `EVENT_PCMA`), and target state-machine entry points (`ecm`, `cfm`, `rmt`, `smt_event`, `pcm`).
- Integration role: this is the coordination hub tying timer callbacks, interrupt-triggered events, and state machines together. Most subsystem code queues events instead of executing deep transitions inline.
- Risks: overflow handling only logs an error when `ev_put` catches `ev_get`; it does not prevent overwrite. There is no locking in this file, so correctness depends on external serialization assumptions.
- Study notes: `ev_dispatcher` updates `ev_get` after each event specifically so `queue_event` can detect overruns; that detail matters for understanding queue safety.

## `sources/bpf-next/drivers/net/fddi/skfp/rmt.c`
Purpose: Ring Management state machine controlling ring operational state, duplicate address detection, beacon/claim monitoring, directed beacon handling, and MAC availability.

- Important symbols/functions: `rmt_init`, `rmt`, internal `rmt_fsm`, timer helpers `start_rmt_timer{0,1,2}`/`stop_*`, duplicate-address helpers `rmt_dup_actions`, `rmt_reinsert_actions`, `rmt_leave_actions`, `rmt_new_dup_actions`.
- Dependencies: SMT timer layer, ECM event queueing, MAC control hooks (`sm_ma_control`, `sm_mac_check_beacon_claim`, `sm_mac_get_tx_state`), MIB fields under `smc->mib.m[MAC0]`, and platform option `SUPERNET_3`.
- Integration role: governs when the station is isolated, non-operational, ring-operational, duplicate-address states, directed beacon, or trace. It determines when MAC unitdata becomes available and when to disconnect/reconnect.
- Key behavior: uses three timers for non-op, stuck beacon, announce/direct/poll timing; transitions react to ring-op/non-op, beacons, claims, TRT expiry, and duplicate-address results. Duplicate-address policy can either leave the ring or force reinsertion based on configuration.
- Risks: behavior depends on multiple flags (`rm_join`, `rm_loop`, `da_flag`, `bn_flag`, `jm_flag`, `dup_addr_test`) plus asynchronous timer and MAC-state events. Comments note chipset-specific directed-beacon handling on non-Supernet-3 hardware.
- Study notes: focus on the main progression `RM0 -> RM1 -> RM2` and the duplicate-detection branch `RM3/RM4/RM5`. The ACTIONS-state pattern mirrors PCM and is important for reading transitions.
