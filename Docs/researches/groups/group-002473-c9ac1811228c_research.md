## `sources/bpf-next/drivers/net/ethernet/i825xx/sun3_82586.h`
Defines the Sun3 OBIO-flavored Intel i82586 hardware ABI: board control bits, fixed MMIO/IRQ constants, and the shared-memory control/data structures the driver must lay out exactly for firmware/NIC consumption.

- Important symbols: `IEOB_*` board bits, `IE_OBIO`, `IE_IRQ`, `SCP_DEFAULT_ADDRESS`; protocol/control structs `scp_struct`, `iscp_struct`, `scb_struct`, `rfd_struct`, `rbd_struct`, command structs for IA/config/multicast/transmit/TDR.
- Dependencies: uses `ETH_ALEN`; otherwise mostly self-contained hardware definitions.
- Integration role: this header is the contract between the driver and the 82586 microcode/shared-memory interface. Many fields are offsets (`*_offset`, `next`) rather than direct pointers.
- Risks: raw C struct layout is critical; embedded host pointers like `char *iscp`, `char *scb_base`, `char *buffer` are architecture-sensitive and only safe if the driver/hardware model expects native pointer width. No explicit packing attributes are present.
- Study notes: command/status macros are split into RU/CU/ACK domains; receive/transmit descriptors use mixed byte/word status conventions, so consumers must interpret low/high bytes carefully.

## `sources/bpf-next/drivers/net/ethernet/ibm/Kconfig`
Top-level Kconfig menu for IBM Ethernet drivers on PowerPC/IBM bus platforms.

- Purpose: gates IBM vendor submenu via `NET_VENDOR_IBM`, then exposes `IBMVETH`, `EHEA`, `IBMVNIC`, and includes `emac/Kconfig`.
- Important config/deps: `NET_VENDOR_IBM` depends on `PPC_PSERIES || PPC_DCR || (IBMEBUS && SPARSEMEM)`; `IBMVETH_KUNIT_TEST` requires built-in `KUNIT=y && IBMVETH=y`.
- Integration role: build-time feature selection and platform scoping for the IBM Ethernet subtree.
- Risks: `IBMVETH_KUNIT_TEST` is intentionally strict and will not build for module/test-all combinations unless conditions match exactly.
- Study notes: `source "drivers/net/ethernet/ibm/emac/Kconfig"` makes EMAC part of the same vendor tree rather than a separate top-level vendor menu.

## `sources/bpf-next/drivers/net/ethernet/ibm/Makefile`
Build dispatcher for IBM Ethernet drivers.

- Purpose: maps Kconfig symbols to objects/subdirs.
- Important symbols: `CONFIG_IBMVETH -> ibmveth.o`, `CONFIG_IBMVNIC -> ibmvnic.o`, `CONFIG_IBM_EMAC -> emac/`, `CONFIG_EHEA -> ehea/`.
- Integration role: ties the IBM subtree into the kernel build graph.
- Risks: none in logic; it is purely declarative.
- Study notes: `ehea` and `emac` are composite subdirectories, while `ibmveth`/`ibmvnic` are single objects at this level.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/Makefile`
Composite object definition for the eHEA driver.

- Purpose: builds `ehea.o` from `ehea_main.o`, `ehea_phyp.o`, `ehea_qmr.o`, and `ehea_ethtool.o`.
- Dependencies: enabled by `CONFIG_EHEA`.
- Integration role: shows the driver’s split: core netdev logic, hypervisor call layer, queue/MR management, and ethtool support.
- Risks: none visible.
- Study notes: absence of extra conditionals implies the entire eHEA stack is always built together once selected.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea.h`
Primary public header for the eHEA driver: constants, bitfield helpers, queue/resource objects, adapter/port state, and exported cross-file APIs.

- Important symbols/config: queue sizing (`EHEA_DEF_ENTRIES_*`, `EHEA_MAX_*`), busmap constants (`EHEA_BUSMAP_START`, shifts/masks), thresholds, speed enums, broadcast/multicast registration bits, `EHEA_BMASK_*` helpers.
- Key structs: `hw_queue`, `ehea_qp`, `ehea_cq`, `ehea_eq`, `ehea_mr`, `ehea_port_res`, `ehea_port`, `ehea_adapter`, plus firmware handle tracking arrays for kdump/crash cleanup.
- Dependencies: Linux net/core/platform APIs, IBM ebus/IO headers, and later headers build on these types.
- Integration role: shared vocabulary and state layout used by `ehea_main.c`, `ehea_qmr.c`, `ehea_hw.h`, and `ehea_phyp*.{c,h}`.
- Risks: many queue sizes and counts assume power-of-two-minus-one semantics; misuse will break ring masking logic elsewhere. `EHEA_MAX_PORT_RES` and fixed arrays cap scaling.
- Study notes: the driver treats memory regions and queue resources as first-class kernel objects, with explicit firmware handles retained for reboot/crash/DLPAR flows.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_ethtool.c`
Implements ethtool operations for link settings, driver info, debug level, and private stats.

- Purpose: bridges `struct ehea_port` state to ethtool’s `get/set_link_ksettings`, stats, and driver metadata.
- Important symbols: `ehea_get_link_ksettings`, `ehea_set_link_ksettings`, `ehea_nway_reset`, `ehea_ethtool_stats_keys`, `ehea_set_ethtool_ops`.
- Dependencies: `ehea_sense_port_attr()` and `ehea_set_portspeed()` from the core/hypervisor path; standard ethtool conversion helpers.
- Integration role: userspace control/inspection entrypoint for negotiated speed, duplex, autoneg, message level, and per-port-resource counters.
- Risks: unsupported speed cases map through a local `u32 speed` variable and fall back to an invalid sentinel path; correctness depends on `port->port_speed` being one of the expected constants. Stats expose only aggregated software counters, not full hardware stats.
- Study notes: the stats table is fixed-size and assumes `EHEA_MAX_PORT_RES == 16`, matching the 16 `"PRx free_swqes"` keys.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_hw.h`
Low-level MMIO/EPA register layout and register access helpers for eHEA queue, CQ, EQ, and MR hardware resources.

- Purpose: defines the memory-mapped register block structs (`ehea_qptemm`, `ehea_cqtemm`, `ehea_eqtemm`, `ehea_mrmwmm`, `ehea_qpedmm`) and inline accessors.
- Important symbols: `QPTEMM_OFFSET`, `CQTEMM_OFFSET`, `EQTEMM_OFFSET`, `epa_load/store`, `ehea_update_sqa/rq1a/rq2a/rq3a`, `ehea_update_feca`, `ehea_reset_cq_n1`, `ehea_reset_cq_ep`.
- Dependencies: `EHEA_BMASK_*` helpers and queue/resource types from `ehea.h`; raw PowerPC IO accessors.
- Integration role: the doorbell/event-reset boundary between software queue bookkeeping and device-visible producer/consumer state.
- Risks: `ehea_update_rq3a()` uses `QPX_RQ1A_VALUE` and `ehea_update_rq1a()` uses `QPX_RQ3A_VALUE`; the naming suggests a likely swapped-mask bug or at least confusing coupling. Raw `__raw_readq/__raw_writeq` plus manual sync means ordering assumptions are architecture-sensitive.
- Study notes: the register structs are sparse and padded to fixed offsets, indicating they mirror hardware documentation rather than normal software data structures.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_main.c`
Main eHEA netdev driver: module params, probe/remove, port lifecycle, RX/TX fast paths, interrupt/NAPI handling, DLPAR memory hooks, sysfs controls, and reset/crash flows.

- Purpose: owns almost all runtime orchestration for adapters, ports, queues, SKB rings, multicast/promisc/VLAN control, and recovery.
- Important symbols/config:
  - Module params: `rq1_entries`, `rq2_entries`, `rq3_entries`, `sq_entries`, `use_mcs`, `prop_carrier_state`, `msg_level`.
  - Platform binding: `ehea_driver`, OF match tables for `"IBM,lhea"` and `"IBM,lhea-ethernet"`.
  - Netdev ops: `ehea_open/stop/start_xmit/get_stats64/set_rx_mode/...`.
  - Recovery/memory hooks: `ehea_reset_port`, `ehea_rereg_mrs`, reboot/memory notifiers, crash cleanup arrays.
- Dependencies: Linux net/core, OF/platform, IBM ebus IRQ APIs, hypervisor call wrappers from `ehea_phyp.*`, queue/MR helpers from `ehea_qmr.*`.
- Integration role: central control plane joining firmware resource management, queue plumbing, Linux netdev registration, and hotplug/memory-notifier behavior.
- Risks:
  - `ehea_port_res_setup()` has a second loop `for (i = def_qps; i < def_qps; i++)`, so the “small_rx” path is dead code.
  - `sscanf(buf, "%d", &logical_port_id)` in sysfs store handlers ignores parse failure.
  - Carrier and reset behavior is spread across async work, tasklets, IRQs, and notifiers; lock/ordering bugs would be easy here.
  - RX refill and queue-stop logic depend heavily on ring sizes being mask-friendly and on `ehea_map_vaddr()` never failing unexpectedly.
- Study notes: the driver distinguishes three receive queues (`RQ1` low-latency inline, `RQ2` 2K buffers, `RQ3` jumbo) and two TX encodings (small immediate `SWQE3`, larger descriptor-based `SWQE2`).

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.c`
Hypervisor-call implementation layer for eHEA.

- Purpose: wraps pSeries `plpar_hcall_*` APIs, adds retry-on-long-busy behavior, logs failures, and encodes/decodes eHEA-specific HCALL argument/result bitfields.
- Important symbols: `ehea_plpar_hcall_norets`, `ehea_plpar_hcall9`, `ehea_h_alloc_resource_{qp,cq,eq,mr}`, `ehea_h_modify/query_*`, `ehea_h_register_rpage*`, `ehea_h_reg_dereg_bcmc`, `ehea_h_reset_events`, `ehea_h_error_data`.
- Dependencies: `asm/hvcall.h`, `ehea_phyp.h`, `ehea_hw.h`, and platform hypervisor semantics (`H_SUCCESS`, `H_BUSY`, `H_AUTHORITY`, long-busy helpers).
- Integration role: strict firmware ABI layer used by queue/resource management and port control code.
- Risks:
  - Error logging intentionally suppresses some `H_AUTHORITY` cases; debugging policy is encoded here, not at call sites.
  - Queue sizing is converted through `get_order_of_qentries()`, so callers must honor the expected “`2^n - 1`” style sizes.
- Study notes: resource allocation returns both firmware handles and derived runtime parameters such as actual queue depth, page counts, LIOBNs, and mapped EPAs.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.h`
Hypervisor ABI header: control-block layouts, bitfield macros, event definitions, and HCALL prototypes.

- Purpose: documents the eHEA pHyp interface in C form.
- Important symbols: event masks/codes (`NEQE_*`, `NELR_*`, `EHEA_EC_*`), QP control register bits (`H_QP_CR_*`), port control block IDs (`H_PORT_CB0..7`), speed enums (`H_SPEED_*`), selection masks, `hcp_epas_ctor/dtor`.
- Key structs: `hcp_modify_qp_cb0/cb1`, `hcp_query_ehea`, `hcp_ehea_port_cb0..cb7`.
- Dependencies: Linux delay API, hypervisor headers, and eHEA core/hardware headers.
- Integration role: shared ABI contract for `ehea_phyp.c` and higher-level driver code that fills/query CBs.
- Risks: these control blocks must match firmware layout exactly; any packing/alignment mismatch would be catastrophic. `hcp_epas_ctor()` assumes `ioremap()` plus page-offset adjustment is sufficient for EPA mapping.
- Study notes: most selection masks are “IBM bit numbering” via `EHEA_BMASK_IBM`, so reading call sites requires translating from documentation bit ranges.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.c`
Queue and memory-region resource manager for eHEA.

- Purpose: allocates queue backing memory, registers it with firmware, creates/destroys CQ/EQ/QP objects, builds the busmap/MR view of system RAM, and fetches error data.
- Important symbols: `hw_queue_ctor/dtor`, `ehea_create/destroy_{cq,eq,qp}`, `ehea_create_busmap`, `ehea_map_vaddr`, `ehea_reg_kernel_mr`, `ehea_gen_smr`, `ehea_error_data`.
- Dependencies: memory-management APIs, hypervisor wrappers, queue/MR definitions from `ehea_qmr.h`.
- Integration role: resource backend used by `ehea_main.c` for all queue/MR lifecycle work.
- Risks:
  - Busmap maintenance is complex: valid/invalid section flags are rebuilt into contiguous virtual bus addresses, and correctness depends on section-based assumptions (`EHEA_SECTSIZE`, hugepage filtering).
  - `ehea_update_busmap()` increments/decrements `ehea_mr_len` per section; misuse or repeated updates on the same section would skew MR length.
  - Forced resource free is used as recovery fallback after `H_R_STATE`, which is robust but indicates state mismatch is expected.
- Study notes: the driver maps physical memory into a synthetic contiguous address space starting at `EHEA_BUSMAP_START`, then registers that virtual bus view as the kernel MR for DMA/reference by queue entries.

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.h`
Definitions for queue entry formats, queue iterators, queue/event polling helpers, and MR/busmap constants.

- Purpose: encodes the software-visible layout of SWQEs/RWQEs/CQEs/EQEs and provides the inline ring helpers used in fast paths.
- Important symbols: `EHEA_WR_ID_*` bit allocation, `ehea_swqe`, `ehea_rwqe`, `ehea_cqe`, `ehea_eqe`, queue size constants, `hw_qeit_*`, `ehea_get_next_rwqe`, `ehea_get_swqe`, `ehea_poll_rq1`, `ehea_poll_cq`.
- Dependencies: `ehea.h`, `ehea_hw.h`, Linux prefetch helpers.
- Integration role: forms the data-plane contract between `ehea_main.c` and the queue memory allocated in `ehea_qmr.c`.
- Risks: ring logic assumes exact queue geometry and toggle-bit semantics from hardware; errors here directly corrupt RX/TX completion processing. `SWQE_HEADER_SIZE` and union layouts must stay synchronized with firmware expectations.
- Study notes: fast-path helpers aggressively prefetch next queue entries/SKB data, showing this file is performance-critical, not just structural.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/Kconfig`
Kconfig for the IBM EMAC family on PPC 4xx/Axon-style embedded platforms.

- Purpose: defines the EMAC driver and its tunables.
- Important config: `IBM_EMAC` depends on `PPC_DCR`, selects `CRC32` and `PHYLIB`; tunables include RX/TX buffer counts, NAPI poll weight, RX copy threshold, and debug.
- Platform feature flags: `IBM_EMAC_ZMII`, `IBM_EMAC_RGMII`, `IBM_EMAC_TAH`, `IBM_EMAC_EMAC4`, and several behavior toggles default to `n` and are meant to be selected by SoC/platform code.
- Integration role: separates generic EMAC support from SoC-specific wiring features.
- Risks: feature symbols are intentionally non-user-facing; enabling the wrong combination elsewhere would misdescribe hardware.
- Study notes: unlike eHEA, this subtree is configured as an embedded MAC stack with several internal capability switches.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/Makefile`
Build rules for the IBM EMAC driver family.

- Purpose: composes `ibm_emac.o` from common core pieces plus optional media-interface helpers.
- Important symbols: always includes `mal.o core.o phy.o`; conditionally adds `zmii.o`, `rgmii.o`, `tah.o` based on platform feature configs.
- Integration role: reveals internal driver layering: MAL DMA engine, core MAC logic, PHY handling, and optional bus/interface blocks.
- Risks: build composition depends entirely on Kconfig-selected platform traits.
- Study notes: this is a classic composite embedded-MAC build, contrasting with eHEA’s hypervisor-backed architecture.
