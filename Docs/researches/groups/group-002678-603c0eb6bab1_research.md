## `sources/bpf-next/drivers/net/fddi/skfp/cfm.c`
- Purpose/integration: hardware-independent CFM state machine for SAS/DAS topology selection; computes per-port withhold criteria, drives `fddiSMTCF_State`, updates MIB path/placement/station-status fields, calls `config_mux()`, queues RMT events, and emits `cfm_state_change()`.
- Important symbols/deps: `AFLAG`/`GO_STATE` implement entry-action states; `selection_criteria()` sets `wc_flag`; `cem_priv_state()` manages private port states `CEM_PST_{DOWN,UP,HOLD}` and restarts PCM via `queue_event(EVENT_PCM+port, PC_START)`; `cf_to_ptype[]` maps CFM state to `fddiMACDownstreamPORTType`; `cem_build_path()` serializes path descriptors from fixed `path_*` byte arrays.
- Risks/study notes: behavior is heavily coupled to `smc->y[*]` flags (`cf_join`, `cf_loop`, `pc_mode`, `scrub`) set elsewhere; state numbers must match SMT MIB enums; `cfm_get_mac_input/output()` encode routing assumptions for ECM trace propagation; peer-wrap signaling is compiled out under `SLIM_SMT`.

## `sources/bpf-next/drivers/net/fddi/skfp/drvfbi.c`
- Purpose/integration: board-dependent control for FBI/SysKonnect hardware: reset/start/stop, watchdog, LED policy, address readout, DAS bypass control, and top-level IRQ entrypoints for MAC/PLC/timer.
- Important symbols/deps: `card_start()` and `card_stop()` sequence PCI/HPI/reset registers in `skfbi.h`; `mac1_irq()` handles FORMAC TX abort/lock/underrun/parity status and restarts TX through `formac_tx_restart()`/`llc_restart_tx()`; `read_address()` reads board MAC and connector/PMD info using `bitrev8`; `init_board()` determines SAS vs DAS and bypass presence from `B0_DAS`.
- Risks/study notes: register programming is highly order-sensitive and guarded by `#ifdef PCI`; address handling mixes physical/home/canonical byte order, so callers must know which representation they want; LED indication depends on PCM state `PC8_ACTIVE` and `rmt_indication()` ring-up semantics.

## `sources/bpf-next/drivers/net/fddi/skfp/ecm.c`
- Purpose/integration: hardware-independent ECM state machine controlling station insertion/removal, bypass sequencing, trace propagation, and path-test timing; entrypoint `ecm()` loops until stable then calls `ecm_state_change()`.
- Important symbols/deps: states `EC0_OUT`..`EC7_DEINSERT`; timers via `start_ecm_timer()`/`stop_ecm_timer()` wrap `smt_timer_*`; hardware hooks are `sm_pm_bypass_req()`, `sm_pm_bypass_present()`, `sm_pm_get_ls()`, and `sm_ma_control()`; `prop_actions()` bridges ECM trace events to PCM using `cfm_get_mac_input/output()` or `pcm_get_s_port()`.
- Risks/study notes: many transitions depend on dual-attach/bypass presence and `path_test` values `PT_*`; `EC6_CHECK` polls hardware line state rather than relying on interrupts; trace logic clears `trace_prop` after acting, so event ordering matters.

## `sources/bpf-next/drivers/net/fddi/skfp/ess.c`
- Purpose/integration: ESS implementation of SMT RAF synchronous-bandwidth handling; validates/request/reply RAF frames, updates SBA-related MIB values, and reconfigures MAC FIFO/TSYNC for synchronous traffic.
- Important symbols/deps: `ess_raf_received_pack()` dispatches `REQUEST_ALLOCATION`, `CHANGE_ALLOCATION`, and `REPORT_ALLOCATION`; `process_bw_alloc()` computes `sync_bw` from payload/overhead and `fddiMACT_Neg`, then calls `ess_config_fifo()` and `set_formac_tsync()`; `ess_send_alc_req()`/`ess_send_response()` build RAF frames with SMT parameters `P0015`..`P3210`.
- Risks/study notes: compiled only with `ESS` and excluded by `SLIM_SMT`; allocation checks are intentionally shallow (`payload <= MAX_PAYLOAD`, `overhead <= 5000`), and comments show disabled `smt_set_obj()` validation; local SBA mode bypasses network send and queues a single pending reply, so reply loss is possible if `sba_reply_pend` is already occupied.

## `sources/bpf-next/drivers/net/fddi/skfp/fplustm.c`
- Purpose/integration: FORMAC+ tag-mode MAC driver core: initializes buffer RAM/FIFOs, claim/beacon frames, multicast CAM, RX/TX queues, ring-up/down behavior, MAC counters, and MAC interrupt handling.
- Important symbols/deps: `init_fplus()`/`init_mac()` program FORMAC registers and BMUs; `smt_split_up_fifo()` derives FIFO layout from receive descriptor counts and ESS sync-traffic mode; `mac2_irq()`/`mac3_irq()` translate hardware status to RMT events and counters; `build_claim_beacon()`/`directed_beacon()` write special frames into FORMAC RAM with `write_mdr()`.
- Risks/study notes: this file is dense with hardware errata workarounds (`CHECK_NPP`, TVX/TMAX fixes, receive threshold comments) and byte-order assumptions (`AIX_REVERSE`, `le32_to_cpu`); FIFO repartition and reinit are destructive and tied to ESS payload state; multicast handling uses a small fixed CAM table and canonical-vs-physical address conversion is easy to misuse.

## `sources/bpf-next/drivers/net/fddi/skfp/h/cmtdef.h`
- Purpose/integration: central compile-time constants for CMT/SMT: topology sizing (`NUMPHYS`, `NUMMACS`, `NUMPATHS`), event IDs, state enums, debug macros, timer/event token helpers, and cross-module prototypes.
- Important symbols/deps: `CONCENTRATOR` is inferred from `NUMPHYS > 2`; event classes/events (`EVENT_*`, `EC_*`, `CF_*`, `PC_*`, `RM_*`) define the dispatcher contract; CFM/ECM state numeric values are shared with MIB/state machines; bottom-half prototypes expose virtually the entire subsystem API.
- Risks/study notes: many files depend on exact numeric identity here, especially state numbers and event encodings; several macros change behavior by build (`DEBUG`, `BOOT`, `SBA`, `ESS`, `TAG_MODE`); `MIB2US()` is an approximation integer divide and can matter in timer reasoning.

## `sources/bpf-next/drivers/net/fddi/skfp/h/fddi.h`
- Purpose/integration: minimal FDDI wire-format definitions: address and MAC frame structs, raw MTU sizes, FC constants, beacon types, and SK-specific indicator bits.
- Important symbols/deps: `struct fddi_addr`, `struct fddi_mac`, FC values like `FC_SMT_INFO`, `FC_BEACON`, `FC_CLAIM`, `FC_SYNC_LLC`, plus `C_INDICATOR`/`A_INDICATOR`/`L_INDICATOR`/`I_INDICATOR`.
- Risks/study notes: the codebase uses both canonical and bit-reversed address forms; `FDDI_RAW_MTU`/`FDDI_RAW` are protocol-level sizes, not socket-buffer guarantees; local indicator bits are SK extensions rather than generic FDDI semantics.

## `sources/bpf-next/drivers/net/fddi/skfp/h/fddimib.h`
- Purpose/integration: defines the in-memory FDDI MIB schema stored inside `smc->mib`, including SMT, MAC, PATH, PORT, private ESS/SBA, and statistics/OID constants.
- Important symbols/deps: `struct fddi_mib` nests `m[NUMMACS]`, `a[NUMPATHS]`, and `p[NUMPHYS]`; enums like `MIB_PATH_*`, `MIB_SMT_STASTA_*`, PMD classes, and OID constants are referenced directly by CFM/ECM/ESS/FORMAC code.
- Risks/study notes: this is both protocol model and live driver state, so many fields are mutated asynchronously by different modules; array sizes are compile-time topology dependent; several “private” fields are consumed by implementation logic, not just management interfaces.

## `sources/bpf-next/drivers/net/fddi/skfp/h/fplustm.h`
- Purpose/integration: data structures and constants for FORMAC+ tag-mode operation: descriptor layouts, queue control blocks, FIFO geometry, multicast bookkeeping, and byte-swap helpers.
- Important symbols/deps: `struct s_smt_fp_txd`/`rxd`, `struct s_smt_tx_queue`/`rx_queue`, `struct s_smt_fifo_conf`, FIFO offsets/sizes (`RBC_MEM_SIZE`, `TX_*_FIFO`, `RX_*_FIFO`), and `struct s_smt_fp` embedded in `smc->hw`.
- Risks/study notes: descriptor structs must match hardware DMA ABI and OS-specific tails from `osdef1st.h`; queue indices (`QUEUE_S`, `QUEUE_A0`, `QUEUE_R1`, `QUEUE_R2`) are hardcoded across modules; endian-reversal macros are part of the descriptor contract, not optional formatting.

## `sources/bpf-next/drivers/net/fddi/skfp/h/hwmtm.h`
- Purpose/integration: hardware-module abstraction for DMA descriptors, RX/TX pipeline state, debug channels, and OS-facing helper macros around descriptor rings.
- Important symbols/deps: `struct hw_modul` holds mbuf pool, receive/transmit software pipes, queue selection state, and descriptor-area pointer; macros like `HWM_GET_TX_PHYS`, `HWM_GET_RX_USED`, `HWM_RX_CHECK` expose ring internals to OS-specific code; frame-status bits (`LOC_TX`, `LAN_TX`, `RING_DOWN`, `OUT_OF_TXD`) describe transmission outcomes.
- Risks/study notes: many macros assume AIX-style byte-reversal wrappers supplied by `osdef1st.h`; flow-control behavior changes if `HWM_NO_FLOW_CTL` is defined; this header is ABI-relevant for any OS-specific descriptor management code.

## `sources/bpf-next/drivers/net/fddi/skfp/h/mbuf.h`
- Purpose/integration: small SMT-local buffer abstraction used for management frames and internal queues.
- Important symbols/deps: `struct s_mbuf`/`SMbuf` contain `sm_next`, `sm_off`, `sm_len`, and fixed `sm_data[M_SIZE]`; `smtod()`/`smtodoff()` provide typed access into payload storage; aliases map to “standard mbuf” names when `NO_STD_MBUF` is unset.
- Risks/study notes: storage is fixed-size and small (`MAX_MBUF` default 4), so code often assumes low concurrency for SMT traffic; `sm_off` is caller-managed, so parsing/building relies on correct alignment and offset discipline.

## `sources/bpf-next/drivers/net/fddi/skfp/h/osdef1st.h`
- Purpose/integration: Linux-first OS adaptation layer loaded before generic headers; selects PCI/tag-mode assumptions, ESS support, descriptor counts, byte order, and OS-specific descriptor tails.
- Important symbols/deps: defines `USE_CAN_ADDR`, `MB_OUTSIDE_SMC`, `SYNC`, `ESS`, `SMT_PANIC(...)`, RX/TX descriptor counts, and `struct s_txd_os`/`s_rxd_os` with `sk_buff` and `dma_addr_t`.
- Risks/study notes: this file fixes major feature surface at compile time; `SBA` is intentionally disabled while `ESS` remains enabled, so only end-station allocation paths are present; AIX byte-swap macros are repurposed for Linux DMA descriptor endianness, which is non-obvious but critical.

## `sources/bpf-next/drivers/net/fddi/skfp/h/sba.h`
- Purpose/integration: state structs for full SBA allocator (`#ifdef SBA`) and always-built ESS-side allocation state (`struct s_ess`).
- Important symbols/deps: SBA side models nodes, sessions, and timer cells for allocator bookkeeping; ESS side tracks `sync_bw_available`, local-SBA mode, pending reply mbuf, computed `sync_bw`, and last allocation transaction ID.
- Risks/study notes: most of the heavy allocator structures are dead in this configuration because `SBA` is off, but `s_ess` is live because `ESS` is on; code reading this header must distinguish compile-time presence carefully.

## `sources/bpf-next/drivers/net/fddi/skfp/h/sba_def.h`
- Purpose/integration: constant pool for SBA/ESS RAF semantics, allocation limits, defaults, and full-SBA state values.
- Important symbols/deps: `MAX_PAYLOAD`, `PRIMARY_RING`, `DEFAULT_OV`, RAF input codes, and, under `SBA`, allocator/session state constants like `SBA_ACTIVE`, `SBA_DENIED`, `MAX_SESSIONS`, `TX_CHANGE`.
- Risks/study notes: ESS uses a subset even when `SBA` is disabled, especially payload/overhead limits and default overhead; some names are legacy and loosely typed (`OK`, `NOT_OK`, `ZERO`), so callers should inspect usage sites rather than infer strong semantics.

## `sources/bpf-next/drivers/net/fddi/skfp/h/skfbi.h`
- Purpose/integration: hardware register map and bit definitions for SysKonnect FBI/FDDI PCI adapters, including control/status registers, timers, LEDs, BMUs, PCI config access, and convenience macros for address/register access.
- Important symbols/deps: register families `B0_*`..`B5_*`, interrupt bits `IS_*`/`IRQ_*`, BMU bits `CSR_*`, memory-register helpers `MARW/MARR/MDRW`, address macros `ADDR`, `FM_A`, `PCI_C`, and `PLC(np, reg)`.
- Risks/study notes: this header is the hardware ABI for nearly every low-level C file; addressing changes under `MEM_MAPPED_IO`, and some macros have side effects (`ADDR` writes RAP bank select); many comments distinguish Da Vinci vs Monalisa hardware variants.

## `sources/bpf-next/drivers/net/fddi/skfp/h/skfbiinc.h`
- Purpose/integration: supplemental hardware/include glue, especially interrupt-mask presets and assembly-friendly aliases.
- Important symbols/deps: `IMASK_FAST` and `ISR_MASK` define the default board interrupt mask used in `drvfbi.c`; numerous `FMA_*` aliases flatten register-address macros for assembly or shared low-level code; `DRV_PCM_STATE_CHANGE` and `DRV_RMT_INDICATION` default to no-ops.
- Risks/study notes: interrupt coverage is partly encoded here rather than in C logic, so changing masks affects global ISR behavior; the default driver hooks are intentionally weak and may be overridden by platform code.

## `sources/bpf-next/drivers/net/fddi/skfp/h/smc.h`
- Purpose/integration: top-level subsystem context and cross-module type composition; `struct s_smc` is the shared mutable state for all SMT/CMT, hardware, timers, queueing, PHYs, MIB, and optional ESS/SBA.
- Important symbols/deps: embeds `smt_config`, `smt_values`, ECM/RMT/PCM/PHY arrays, event queue, SRF state, `fddi_mib`, and `s_ess`; also defines many internal structs (`s_ecm`, `s_rmt`, `s_phy`, `s_srf`, etc.) and exported driver entrypoints.
- Risks/study notes: most modules communicate indirectly by mutating `smc`, so understanding ownership of fields is essential; layout matters because comments state everything after `hw` gets zeroed by defaults initialization; compile-time feature flags change the size and meaning of the context.

## `sources/bpf-next/drivers/net/fddi/skfp/h/smt.h`
- Purpose/integration: SMT 6.1/7.2 wire-format definitions for headers, parameters, and common management/RAF frames.
- Important symbols/deps: `struct smt_header`, parameter structs `smt_p_*`, frame structs like `smt_nif`, `smt_sif_config`, `smt_ecf`, `smt_rdf`, and RAF-specific `smt_sba_*`; parameter IDs/meanings here are consumed by ESS and generic SMT builders/parsers.
- Risks/study notes: layout/alignment is protocol-critical; many comments note padding and swap-string expectations; RAF parameter structs use path-index and payload/overhead fields that interact with special endian handling in PMF/ESS code.

## `sources/bpf-next/drivers/net/fddi/skfp/h/smt_p.h`
- Purpose/integration: generated numeric constants for SMT parameter IDs used by parsers/builders.
- Important symbols/deps: dense list of `SMT_Pxxxx` macros, including RAF-related `SMT_P0015`..`SMT_P001D`, condition/event parameters, and ESS/SBA-only IDs gated by `#ifdef`.
- Risks/study notes: this is low-level glue rather than behavior, but code like `sm_to_para()` and RAF validation depends on exact numeric identity; since it is generated, edits should be treated as schema changes.

## `sources/bpf-next/drivers/net/fddi/skfp/h/smtstate.h`
- Purpose/integration: shared symbolic state definitions for SMT state machines and exported snapshot structs for PCM state reporting.
- Important symbols/deps: under non-`KERNEL` builds it defines numeric PCM/CFM/ECM/RMT states and modes; always defines `struct pcm_state` and `struct smt_state` used by state-query interfaces.
- Risks/study notes: `cfm.c`/`ecm.c` include this with `KERNEL` defined, so they rely on state values from `cmtdef.h` instead; the dual-source state definitions mean readers must track which header provides the active numeric values in a given compilation path.
