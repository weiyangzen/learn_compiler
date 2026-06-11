## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.5.1.c`
- Purpose: Static SoC description for IPA v3.5.1, exporting `ipa_data_v3_5_1` with endpoint, resource, memory, QSB, and power tables consumed at probe/setup time.
- Important symbols/configuration: `enum ipa_resource_type`, `enum ipa_rsrc_group_id`, `ipa_qsb_data[]`, `ipa_gsi_endpoint_data[]`, `ipa_resource_{src,dst}[]`, `ipa_mem_local_data[]`, `ipa_power_data`, and final `const struct ipa_data ipa_data_v3_5_1`.
- Dependencies/integration: Builds against `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, `ipa_version.h`; endpoint entries bind IPA endpoint names to `(EE, channel_id, endpoint_id)` plus GSI ring sizes and IPA endpoint config such as `resource_group`, checksum/qmap, aggregation, and DMA command path.
- Risks: Hard-coded resource-group indices must stay aligned with endpoint `.config.resource_group`; memory offsets/canary counts are ABI-like hardware contracts; `backward_compat` bits are version-specific and easy to regress; `.limits[1]` in `ipa_resource_dst[]` is positional rather than symbolic.
- Study notes: This is an older layout with two QSB masters, explicit backward-compat flags, smaller SMEM/IMEM, `MODEM_LAN_TX` present, and per-version memory map differences that later files steadily expand.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.11.c`
- Purpose: IPA v4.11 configuration block, exposing `ipa_data_v4_11` and the platform-specific resource/memory/channel topology for this generation.
- Important symbols/configuration: Single-master QSB config with `max_reads_beats`; AP command/AP LAN/AP modem endpoint tuples plus modem peers; resource groups include `DST_DRB_IP`; RX modem buffer grows to `32768`; memory map adds `AP_HEADER`, `NAT_TABLE`, quota/tethering/drop stats, and `END_MARKER`.
- Dependencies/integration: Same config headers as other data files; `ipa_gsi_endpoint_data[]` drives `gsi_init()` channel creation, while `ipa_mem_data` and `ipa_resource_data` inform IPA-local memory programming and resource QoS setup.
- Risks: Resource and endpoint group names imply semantic partitioning not enforced here; large memory table is pure offset/size data with no runtime validation in this file; omission of `backward_compat` means behavior relies on later generic code paths only.
- Study notes: Compared with v4.7/v4.9, this keeps the later v4-style memory layout but uses `DST_UL_DL_DPL`/`DST_DRB_IP` grouping and a 60 MHz core clock.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.2.c`
- Purpose: IPA v4.2 SoC description; notably simpler than later v4.x variants and exported as `ipa_data_v4_2`.
- Important symbols/configuration: Minimal source/destination group enums, one DDR QSB entry, eight endpoint definitions including modem command/LAN RX peers, and source TX sequencing that still uses `IPA_SEQ_1_PASS_SKIP_LAST_UC`.
- Dependencies/integration: Endpoint/channel table feeds GSI setup; memory table and power/interconnect table feed IPA setup and power voting; older-style hashed filter/route regions have `size = 0`, signaling different table capabilities.
- Risks: v4.2 needs special runtime handling elsewhere for modem channel allocation and flow control; zero-sized hashed regions and fixed offsets are easy to misuse if higher layers assume hashed tables exist; deprecated `imem_addr`/`imem_size` are still populated here.
- Study notes: This file is the clearest “transition” generation: v4 register model, but older feature set, no `backward_compat`, and much smaller memory/resource provisioning than v4.5+.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.5.c`
- Purpose: IPA v4.5 configuration snapshot, exporting `ipa_data_v4_5` and a richer resource/memory map than v4.2.
- Important symbols/configuration: Two QSB masters (DDR + PCIe), source/destination group enums with several `UNUSED_*` slots plus `UC_RX_Q`/`UC`, endpoint set including `MODEM_DL_NLO_TX`, large modem proc context/NAT/stats/event-ring memory layout, and `core_clock_rate = 150 MHz`.
- Dependencies/integration: The resource groups referenced in endpoint configs must match the resource tables; `ipa_mem_local_data[]` is later consumed to lay out IPA-local tables, headers, stats, and UC event ring regions.
- Risks: Comments flag uncertainty around clocking and interconnect semantics (`150? 60?`, `unused?` average bandwidth), so these values are likely derived from incomplete vendor sources; unused resource groups still consume indexed slots and must not be renumbered casually.
- Study notes: This is the first provided file with the “larger v4” memory layout that later v4.9 mostly keeps; compare it to v4.7 for a trimmed resource model using the same rough memory footprint.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.7.c`
- Purpose: IPA v4.7 platform data, similar operationally to v4.11 but with a simplified resource-group model and different bandwidth/clock annotations.
- Important symbols/configuration: One source and one destination group only, single DDR QSB entry, seven endpoint definitions, v4.11-like memory map with NAT/quota/tether/drop stats, and `ipa_power_data` with a comment about downstream disagreement on clock rate.
- Dependencies/integration: `ipa_data_v4_7` plugs into generic IPA/GSI setup via `ipa_data.h`; endpoint/channel metadata shapes GSI ring sizing and endpoint feature flags such as checksum/qmap/filter support.
- Risks: The `core_clock_rate` comment explicitly documents ambiguity between downstream DT/code values; resource tables are very tight fixed allocations (`8/8/18/2/15`, `7/2`) so hardware assumptions are encoded in constants rather than derived.
- Study notes: This is structurally close to v4.11, but without `DST_DRB_IP` or extra source groups; good comparison point for how much complexity later resource partitioning adds without changing the general GSI endpoint model.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.9.c`
- Purpose: IPA v4.9 configuration, bridging the larger v4 memory layout with more explicit DMA/UC/DRB resource partitions.
- Important symbols/configuration: Resource groups add `SRC_DMA`, `SRC_UC_RX_Q`, `DST_DMA`, `DST_UC`, `DST_DRB_IP`; endpoint list resembles v4.7/v4.11 but IDs/channels change; resource tables are much larger for UL/DL (`descriptor_buff = 38`, `ack = 30`) and add destination data sectors for DRB IP.
- Dependencies/integration: Channel/event sizing and endpoint roles are consumed by `gsi_init()`; resource partitions likely back multiple traffic classes that IPA setup code programs through generic `ipa_resource_data`.
- Risks: More groups mean more index coupling between tables and endpoint configs; `max_reads = 0` means “hardware max” rather than literal zero, so callers must respect version semantics; there is a stray blank entry formatting in interconnect data but no functional issue visible here.
- Study notes: v4.9 looks like the resource-model precursor to v5.x: explicit DMA/UC/DRB buckets and the same general v4.5 memory organization, but still `modem_route_count = 8` and no ULSO resource type.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.0.c`
- Purpose: IPA v5.0 platform data, exporting `ipa_data_v5_0` and introducing the v5-era resource and memory layout.
- Important symbols/configuration: New destination resource type `IPA_RESOURCE_TYPE_DST_ULSO_SEGMENTS`; split UL/DL source and destination groups plus `URLLC`, `U_RX_QC`, `QDSS`, `CV2X`, `DRB_IP`; QSB limits become effectively unlimited; `modem_route_count` increases to `11`; memory map starts with `IPA_MEM_UC_EVENT_RING` at offset `0x0000`.
- Dependencies/integration: This data drives newer GSI programming paths that treat event-ring index encoding differently for v5+; memory layout changes matter to immediate command setup (`ipa_cmd.c`) and IPA-local table/header programming.
- Risks: Many resource-group enum slots are defined but unused by the visible endpoint list; QSB values of zero mean special hardware semantics, not absent configuration; more endpoint and table space increases sensitivity to offset mistakes.
- Study notes: v5.0 is the main architectural jump in this subset: more modem routes, v5 memory placement, bigger AP filter route/stat blocks, and explicit ULSO capacity tracking.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.2.c`
- Purpose: IPA v5.2 SoC description; a leaner v5 resource model exported as `ipa_data_v5_2`.
- Important symbols/configuration: Resource groups collapse to UL/DL/URLLC and UL/DL/DRB_IP on destination side; QSB is DDR-only with `13/13/0`; endpoint list remains seven entries but channel/endpoint IDs differ from v5.0/v5.5; memory map keeps v5-style tables but shifts offsets and omits deprecated IMEM fields.
- Dependencies/integration: Consumed through the same `ipa_data` interface; `ipa_mem_data` here only supplies `smem_size`, implying IMEM address/size must come from DT or another path as noted in `ipa_data.h`.
- Risks: Removing `imem_addr/imem_size` from this table raises dependence on external DT correctness; `DST_UNUSED_1` exists as a positional placeholder; contributor/date metadata changed, so backports/merges may need extra scrutiny.
- Study notes: Compare this against v5.0 and v5.5 to see what is stable in v5.x: same ULSO resource type and `modem_route_count = 11`, but a simpler resource-group topology and smaller memory footprint than v5.0.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.5.c`
- Purpose: IPA v5.5 configuration block, close to v5.0 in topology but with updated offsets/QSB tuning, exported as `ipa_data_v5_5`.
- Important symbols/configuration: Source groups mirror v5.0 (`UL`, `DL`, `URLLC`, `U_RX_QC`), destination groups include several unused slots plus `UC` and `DRB_IP`; QSB sets unlimited writes but bounded reads; memory layout largely matches v5.x with AP filter regions interleaved into stats/tethering space.
- Dependencies/integration: Generic IPA/GSI setup consumes `ipa_data_v5_5`; the v5 register model in `gsi_reg.c`/`gsi.c` is expected for event-ring indexing and channel programming.
- Risks: Multiple `UNUSED_*` groups make index stability critical; QSB semantics again rely on hardware interpretation of zero; memory offsets differ subtly from v5.0/v5.2, so copying command/table offsets across versions would be unsafe.
- Study notes: v5.5 reads like a tuned derivative of v5.0: same route count and endpoint roles, nearly same resource tables, but changed QSB policy and slightly reshuffled local-memory regions.

## `sources/bpf-next/drivers/net/ipa/gsi.c`
- Purpose: Core GSI runtime for IPA, covering ring management, channel/event-ring programming, interrupt handling, command submission, suspend/resume, and the bridge between hardware completions and `gsi_trans` lifecycle.
- Important symbols/configuration: `struct gsi_event`, `union gsi_channel_scratch`, command/interrupt constants, state-machine helpers (`gsi_channel_*_command`, `gsi_evt_ring_*_command`), ring helpers (`gsi_ring_virt`, `gsi_ring_index`, doorbells), ISR stack (`gsi_isr_*`), setup/teardown (`gsi_init`, `gsi_setup`), and channel programming logic that branches on IPA version.
- Dependencies/integration: Depends on register descriptions (`gsi_reg.h`, `reg.h`), transaction core (`gsi_trans.*`), IPA config (`ipa_data.h`), and callbacks into IPA/network integration (`ipa_gsi_*`, `ipa_cmd_pool_*`, NAPI). The `ipa_gsi_endpoint_data[]` tables from `ipa_data-v*.c` are the direct input to `gsi_channel_init()`.
- Risks: Command completion uses one shared `completion`, so the “one command at a time” locking discipline is essential; many paths rely on modulo ring arithmetic correctness; `gsi_channel_init()` unwind appears to call `gsi_channel_exit_one(&gsi->channel[data->channel_id])` instead of indexing `data[i]`, which looks like a visible cleanup bug; event-to-transaction lookup failures return early and may leave hardware progress unacknowledged.
- Study notes: Key version pivots are IPA v4.0 suspend/start behavior, v4.2 modem-channel generic commands, v4.5 channel-type encoding, v4.9 `DB_IN_BYTES`, and v5.0 moving event-ring index programming from `CH_C_CNTXT_0` to `CH_C_CNTXT_1`.

## `sources/bpf-next/drivers/net/ipa/gsi.h`
- Purpose: Public GSI interface and core data structures shared with the rest of the IPA driver.
- Important symbols/configuration: Capacity constants (`GSI_CHANNEL_COUNT_MAX`, `GSI_EVT_RING_COUNT_MAX`, `GSI_TLV_MAX`), ring/transaction/channel/event/GSI structs, channel/event state enums, and exported lifecycle/API functions such as `gsi_init`, `gsi_setup`, `gsi_channel_start/stop/reset`, suspend/resume, and modem flow control.
- Dependencies/integration: Included by IPA-layer code (`ipa.h`, `ipa_cmd.c`, likely endpoint/power logic) and paired with internal-only helpers from `gsi_private.h`; embeds NAPI and network-stack accounting fields directly in `struct gsi_channel`.
- Risks: Structs expose version-sensitive semantics such as “event_bitmap set bits mean unavailable” and TX-only counters embedded in all channels; channel/event array sizes are compile-time caps, while actual hardware support is discovered later and must be respected.
- Study notes: `struct gsi` is the central runtime object; understanding its bitmaps, mutex/completion pair, and embedded arrays makes `gsi.c` much easier to follow.

## `sources/bpf-next/drivers/net/ipa/gsi_private.h`
- Purpose: Narrow internal header for `gsi.c` and `gsi_trans.c`, exposing only transaction/ring helpers not meant for the wider IPA driver.
- Important symbols/configuration: `GSI_RING_ELEMENT_SIZE` fixed at 16 bytes, plus prototypes for transaction-state transitions, transaction-map lookup, channel update/cancel helpers, doorbell/ring accessors, and TX accounting callbacks.
- Dependencies/integration: Sits between `gsi.c` and `gsi_trans.c`; allows the main runtime to manipulate transaction state without exposing these mechanics through `gsi.h`.
- Risks: The fixed ring element size is ABI-critical and assumed by both event and TRE layouts; any mismatch between this constant and hardware/register programming would break DMA/ring parsing system-wide.
- Study notes: This header effectively documents the division of labor: `gsi.c` owns hardware and interrupts, `gsi_trans.c` owns transaction bookkeeping.

## `sources/bpf-next/drivers/net/ipa/gsi_reg.c`
- Purpose: Version-aware register-table selection and `gsi` MMIO mapping/unmapping.
- Important symbols/configuration: `gsi_reg_id_valid()`, `gsi_reg()`, `gsi_regs()`, `gsi_reg_init()`, and `gsi_reg_exit()`. The version switch maps IPA versions onto one of several `struct regs` tables, reusing tables across compatible revisions.
- Dependencies/integration: Uses `gsi_reg.h` register IDs and external `gsi_regs_v*` definitions; called early from `gsi_init()` before any MMIO access in `gsi.c`.
- Risks: Register validity is enforced only by `WARN()` plus `NULL` return, so callers assume correct version gating; version grouping is explicit and must be updated when new IPA variants reuse or diverge from existing register layouts.
- Study notes: The important architectural point is that IPA version selects the GSI register schema, not just feature flags; v4.2 reuses `gsi_regs_v4_0`, v5.0/5.2/5.5 reuse `gsi_regs_v5_0`.

## `sources/bpf-next/drivers/net/ipa/gsi_reg.h`
- Purpose: Register-ID catalog plus field/opcode/interrupt enums for GSI register encoding and decoding.
- Important symbols/configuration: `enum gsi_reg_id`, per-register field enums, command opcodes (`gsi_ch_cmd_opcode`, `gsi_evt_cmd_opcode`, `gsi_generic_cmd_opcode`), IRQ bit enums, error/result enums, and extern declarations for versioned register tables.
- Dependencies/integration: Used together with the generic `reg.h` helpers (`reg_encode`, `reg_decode`, `reg_offset`, `reg_n_offset`) throughout `gsi.c`; `gsi_reg.c` uses the same IDs for validation and version dispatch.
- Risks: Field availability is version-dependent and documented only in comments/enums; misuse of a field on the wrong version would silently produce bad register values unless guarded elsewhere.
- Study notes: This file is the semantic map for MMIO code; understanding the opcode/field enums makes the opaque `reg_encode()` calls in `gsi.c` readable.

## `sources/bpf-next/drivers/net/ipa/gsi_trans.c`
- Purpose: Transaction engine layered on top of GSI rings, handling resource reservation, SGL/DMA mapping, TRE formatting, batching, completion, and per-channel transaction pools.
- Important symbols/configuration: `struct gsi_tre`, pool allocators (`gsi_trans_pool_*`), transaction-state movers, reservation accounting with `tre_avail`, alloc/add/commit/free APIs, `gsi_trans_tre_fill()`, `gsi_channel_trans_cancel_pending()`, and single-byte read helpers.
- Dependencies/integration: Works with `gsi.c` via `gsi_private.h`, with IPA command code via `ipa_cmd.h`, and with IPA completion callbacks via `ipa_gsi_trans_complete()`/`ipa_gsi_trans_release()`. Channel properties like `trans_tre_max` and ring counts come from `gsi_channel` setup, itself derived from `ipa_data`.
- Risks: Pool allocation is monotonic/bump-pointer and correctness depends on TRE reservation discipline rather than explicit frees; `gsi_trans_cmd_add()` ignores its `buf` parameter and relies on caller-filled payload memory; transaction state progression uses wraparound arithmetic on `u16` indices and is easy to break with off-by-one changes.
- Study notes: The crucial abstraction is “reserve TREs first, then all other resources become guaranteed”; commit may defer ringing the doorbell to batch transactions, and completion is driven by mapping the last TRE of each transaction back from the event ring.

## `sources/bpf-next/drivers/net/ipa/gsi_trans.h`
- Purpose: Public transaction API for higher IPA layers and command code.
- Important symbols/configuration: `IPA_COMMAND_TRANS_TRE_MAX`, `struct gsi_trans`, pool APIs, transaction allocation/add/commit helpers, and single-byte read helpers.
- Dependencies/integration: Included by `ipa_cmd.c` and likely endpoint data-path code; paired with `gsi_trans.c` implementation and `gsi.h` channel/runtime definitions.
- Risks: The union in `struct gsi_trans` overlays opaque `data` with `cmd_opcode[]`, so callers must respect command-vs-data transaction usage; `used_count` and `rsvd_count` are small `u8` fields, safe only because channel TLV limits are kept bounded elsewhere.
- Study notes: The API is intentionally low-level: callers build SGL-backed or command-backed transactions, but ownership transfers to the core once committed.

## `sources/bpf-next/drivers/net/ipa/ipa.h`
- Purpose: Top-level IPA driver state container tying GSI, IPA registers/memory, endpoint metadata, power, modem state, and setup orchestration together.
- Important symbols/configuration: `struct ipa` with embedded `struct gsi`, memory/table bookkeeping, endpoint state bitmaps, `channel_map`/`name_map`, modem/QMI fields, and the `ipa_setup()` declaration.
- Dependencies/integration: Aggregates `gsi.h`, `ipa_endpoint.h`, `ipa_mem.h`, `ipa_qmi.h`, and `ipa_version.h`; used by setup/config/command layers to access both hardware state and the GSI subsystem.
- Risks: Large shared state object with many coupled bitmaps and pointer maps; endpoint counts and maps must remain consistent with `ipa_data` and GSI channel initialization; several fields are only valid after specific init/config/setup stages.
- Study notes: For this subset, `struct ipa` matters mainly because `ipa_cmd.c` and GSI callbacks use `container_of(trans->gsi, struct ipa, gsi)` to climb back to IPA-global state.

## `sources/bpf-next/drivers/net/ipa/ipa_cmd.c`
- Purpose: Immediate-command builder for issuing IPA control operations through the AP command TX GSI channel.
- Important symbols/configuration: Hardware payload structs for table init, header init, register write, packet init, DMA shared memory, and tag status; validation helpers (`ipa_cmd_*_valid`); command-pool helpers; builders like `ipa_cmd_table_init_add`, `ipa_cmd_hdr_init_local_add`, `ipa_cmd_register_write_add`, `ipa_cmd_dma_shared_mem_add`; pipeline clear sequence helpers.
- Dependencies/integration: Built on `gsi_trans` command transactions and `ipa_cmd_payload_alloc()` from the AP command endpoint’s DMA pool; depends on IPA memory layout (`ipa_mem_find`, `ipa->mem_offset`), register definitions (`ipa_reg`), and endpoint naming (`ipa->name_map`).
- Risks: Payload layouts are hardware ABI; version-specific opcode/flag encoding for v4.0+ and v5.0+ is subtle; offset/size validation is split across several helpers and must happen before issuing commands; pipeline-clear completion relies on a special command TX data transfer and `ipa->completion`.
- Study notes: This file shows how higher-level IPA operations are encoded into generic GSI TREs: one immediate command equals one TRE whose `len_opcode` field carries the IPA opcode instead of a byte count.

## `sources/bpf-next/drivers/net/ipa/ipa_cmd.h`
- Purpose: Public interface for IPA immediate commands and command-channel pool management.
- Important symbols/configuration: `enum ipa_cmd_opcode`, validation/command-builder prototypes, pipeline clear helpers, and command transaction allocation/init APIs.
- Dependencies/integration: Consumed by `ipa_cmd.c` implementation and any IPA setup code that needs to enqueue immediate commands on the AP command endpoint.
- Risks: Opcodes are hardware-defined and version-sensitive in encoding even when enum values stay constant; API assumes caller already has valid IPA-local offsets, sizes, and DMA buffers.
- Study notes: `IPA_CMD_NONE` is intentionally used as a “normal data transfer” sentinel by the GSI transaction layer, which explains some mixed command/data logic in `gsi_trans.c`.

## `sources/bpf-next/drivers/net/ipa/ipa_data.h`
- Purpose: Shared schema for all per-version IPA/GSI configuration tables in `data/ipa_data-v*.c`.
- Important symbols/configuration: QSB, channel, endpoint, resource, memory, interconnect, power, and top-level `struct ipa_data` definitions, plus `IPA_RESOURCE_GROUP_MAX`, QSB master IDs, and extern declarations for every exported version table.
- Dependencies/integration: Included by both configuration producers (`ipa_data-v*.c`) and consumers (`gsi.c`, IPA setup code); endpoint configuration schema directly feeds GSI channel initialization and IPA endpoint programming.
- Risks: Many fields are “indexed by enum position” contracts rather than named associations; deprecated IMEM fields still exist for backward compatibility; comments note semantic constraints such as power-of-two ring sizes and version-specific QSB fields.
- Study notes: This header is the key to reading every `ipa_data-v*.c` file: those files are just populated instances of these structs, with version-specific constants and array shapes.
