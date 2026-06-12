# Chunk Research: chunk_558c79b95510_0001

Source: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`
Line range: 1-4703

## Scope

This chunk is the beginning of `bnx2x_reg.h`, a generated-style hardware register map for the Broadcom/QLogic bnx2x Everest NIC driver. It opens the include guard and defines MMIO register addresses, register-array base addresses, register-array sizes, and bit masks for many hardware blocks. There is almost no executable C logic in this range; the only non-macro API declaration is `extern const u32 dmae_reg_go_c[]` at line 871.

The file comments define access semantics used throughout the chunk: `R`, `RC`, `RW`, `ST`, `W`, `WB`, and `WR`. These comments are part of the API contract because callers must know whether reads clear status, writes are write-only or write-one-to-clear, and wide-bus regions require consecutive 32-bit accesses.

## API Surface

- Header guard: `BNX2X_REG_H` begins at lines 23-24 and remains open beyond this chunk.
- Hardware register address macros dominate the API. Major prefixes and visible ranges are:
  - `ATC` lines 26-43: address translation/cache interrupt, parity, and init registers.
  - `BRB1` lines 45-174: buffer block thresholds, pause/XON/XOFF settings, LLFC settings, statistics, guaranteed buffer accounting, and soft reset.
  - `CCM`, `CDU`, `CFC`, `CSDM`, `CSEM` lines 176-717: connection manager, context data unit, context fetch controller, Cstorm SDM, and Cstorm SEM registers.
  - `DBG`, `DMAE`, `DORQ`, `HC`, `IGU` lines 719-1012: debug parity, DMA engine command/go registers, doorbell queue, legacy host coalescing, and interrupt generation unit.
  - `MCP`, `MISC`, `MSTAT` lines 1013-1934: management processor, NVM/GPIO/AEU/reset/PLL/power/port-mode controls, and MAC statistics.
  - `NIG` lines 1904-2724: network interface gateway masks, MAC/BRB/PBF/LLH/PTP/LLFC/LED/port arbitration/status registers.
  - `PBF`, `PB`, `PGLUE_B`, `PRS` lines 2726-3393: packet buffer, PCI glue, function-level reset/error reporting, parser classification/headers/context-load registers.
  - `PXP2`, `PXP` lines 3394-3956: PCI request/host/glue, inbound interrupts, ILT/L2P, byte-swap, bandwidth, read/write queue controls, and host doorbell handling.
  - `QM`, `SEM_FAST`, `SRC`, `TCM`, `TM` lines 3959-4703: queue manager, SEM fast parity reset, searcher, Tstorm connection manager, and the beginning of timers.
- Register-array size macros visible here include `CCM_REG_XX_DESCR_TABLE_SIZE`, `CFC_REG_ACTIVITY_COUNTER_SIZE`, `CFC_REG_INFO_RAM_SIZE`, `CFC_REG_LINK_LIST_SIZE`, `DMAE_REG_CMD_MEM_SIZE`, `HC_REG_MAIN_MEMORY_SIZE`, `IGU_REG_MAPPING_MEMORY_SIZE`, and `TCM_REG_XX_DESCR_TABLE_SIZE`.
- Bit-mask macros use `(0x1 << n)` style for interrupt/status fields, for example ATC interrupt bits, HC config bits, IGU block config bits, NIG interrupt masks, PGLUE_B interrupt bits, and PXP2 interrupt bits.

## Control Flow And Hardware Flow

There is no function-level software control flow in this chunk. The effective flow is hardware sequencing encoded through register names and comments:

- Initialization flows use explicit init/start/done registers. Examples include ATC array init/done, PBF init bits, PXP2 read-side init start/done, CFC AC/CAM/LL init done, and credit-init registers for CM, DMAE, DORQ, CSDM, TCM, and TM.
- Interrupt handling flow generally follows status, mask, and clear/status-clear register triplets: `*_INT_STS`, `*_INT_MASK`, `*_INT_STS_CLR`, and `*_PRTY_STS`, `*_PRTY_MASK`, `*_PRTY_STS_CLR`. Many status-clear registers are `RC`, so ordinary reads can acknowledge hardware events.
- Doorbell flow is represented by DORQ and PXP host registers: doorbell extraction offsets, VF CID windows, doorbell FIFO thresholds/fill level/full state, response credits, and PXP host discard controls for close-gate handling.
- Packet RX/TX flow spans NIG, PRS, BRB1, PBF, QM, and CM registers. The chunk defines LLH classification keys, VLAN/MAC/IP/UDP/TCP matching, parser context-region selection, BRB backpressure thresholds, PBF task/credit accounting, NIG MAC/PBF/BRB interface enables, and QM physical queue/VOQ mappings.
- PCI/DMA flow spans DMAE, PGLUE_B, PXP2, and PXP registers. The chunk exposes DMAE command memory and go registers, PCI glue FLR/error/was-error registers, inbound interrupt tables, ILT/L2P ranges, endian/swap modes, request bandwidth settings, and PXP host zone permission memory.
- Queueing and arbitration flow appears in CSEM, CCM/TCM, NIG TX arbiter, PBF ETS arbiter, PXP2 request bandwidth arbiters, and QM WRR/VOQ/credit registers.

## State And Data

- Most macros name persistent device state in MMIO space, not software variables. State categories include interrupt state, parity state, clear-on-read latches, credits, thresholds, hardware FIFO occupancy, context memory bases, queues, port/VF/PF configuration, GPIO/SPIO pin state, PLL/reset state, and packet classification tables.
- Wide-bus (`WB`) regions expose hardware memories such as BRB LL RAM, CSEM fast/passive/pram memory, HC main memory, IGU mapping/prod-cons memory, NIG BMAC/PTP/timesync regions, CFC info/link-list memory, PXP/PXP2 tables, and TM linear timer physical addresses.
- Statistics registers are frequently clear-on-read or cyclic. Examples include BRB full/pause cycles, CSDM message counters, CSEM message counters, PRS packet counters, PBF credit/task counters, NIG RX/TX statistics, QM counters, and TM scan counters.
- Several state machines have close-gate or disable inputs: BRB soft reset, CSEM FIC/PAS disable, DMAE interface enables, DORQ IF/mode registers, PBF disable-new-task/disable-PF/VF, PXP/PXP2 input/discard controls, SRC soft reset, and many CM interface enables.
- Function and virtualization state is visible through PF/VF usage counters, VF CID ranges, PGLUE_B PF/VF FLR/error registers, IGU mapping memory, PXP zone permissions, and PXP2 pretend-function registers.

## Dependencies

- The macros depend on Linux integer typedefs, especially `u32` for the `dmae_reg_go_c` declaration. The type is not defined in this header and must be available through including translation units.
- Runtime users are expected to combine these constants with driver MMIO helpers such as register read/write, DMAE command programming, interrupt masking, parity handling, and chip-generation conditionals defined outside this chunk.
- Many values are meaningful only with chip-family knowledge (`E1`, `E1H`, `E1.5`, `E2`, `E3 B0`, four-port mode, MF mode, SR-IOV PF/VF mode). The constants themselves do not encode applicability checks.
- Comments reference named hardware register fields in generated notation, such as `~ccm_registers_*`, `~misc_registers_*`, and `~nig_registers_*`; those field-level definitions are not present in this chunk.
- Register arrays require callers to know indexing rules and stride. Some comments specify index semantics, but many array bases rely on external code conventions.

## Risks And Sharp Edges

- Clear-on-read semantics are common. Using `RC`/`ST` registers for diagnostics can acknowledge interrupts or zero statistics unexpectedly.
- Wide-bus regions require ordered consecutive 32-bit accesses. Treating `WB` addresses as ordinary scalar registers can produce partial or inconsistent hardware state.
- Several registers are write-only or write-one-to-clear. Read-modify-write patterns are unsafe for these definitions unless the access type is verified.
- There are duplicate macro definitions in this chunk: `DORQ_REG_RSPB_CRD_CNT` at lines 850 and 855, `MCP_REG_MCPR_CPU_PROGRAM_COUNTER` at lines 1015 and 1022, and the `NIG_LLH0_BRB1_DRV_MASK_REG_LLH0_BRB1_DRV_MASK_*` masks repeated at lines 1904-1908 and 1935-1939. They currently repeat identical values, but regenerated or edited copies could silently diverge.
- Some comments describe non-obvious hardware ordering constraints. The BRB1 free-list/parser-credit register at lines 55-61 warns that after reset the first RBC access must be a write and later RBC writes can hang the device.
- The header exposes reset, PLL, NVM, GPIO/SPIO, MCP scratch/NVM, and PCI pretend-function controls. Misuse can affect the whole device, not just one queue or port.
- Register applicability varies by chip generation; comments note removed registers and E3 B0 replacements in PBF/NIG. Callers must gate by hardware revision outside this header.
- Several bitfield comments contain typos or ambiguous ranges inherited from generated documentation. Consumers should not infer bit widths solely from prose when a named mask or implementation usage exists elsewhere.

## Unresolved Cross-Chunk References

- The include guard is not closed in this chunk; later chunks contain the remaining register definitions and final `#endif`.
- The `TM_REG_*` timer block starts at line 4665 and is cut off at `TM_REG_LIN0_PHY_ADDR` on line 4703. Later chunks must cover the rest of timer configuration, interrupt/parity registers, and any timer memory sizes.
- The `dmae_reg_go_c[]` declaration needs its definition, likely in a companion C file, to map DMAE command indexes to `DMAE_REG_GO_C*` addresses.
- This chunk defines only some numbered array entries for several blocks. Later chunks or external code may complete families such as PGLUE_B PF/VF tables, QM queue mappings, TM timer arrays, NIG port variants, and chip-generation-specific register sets.
- No access helpers are defined here. The actual semantics depend on external call sites that use these macros with MMIO read/write helpers, masking conventions, sleep/poll loops, and hardware reset sequencing.
