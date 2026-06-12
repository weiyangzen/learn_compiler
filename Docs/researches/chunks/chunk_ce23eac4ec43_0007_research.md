# Chunk Research: chunk_ce23eac4ec43_0007

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 27902-32833

## Scope

This chunk is a generated-style register block map for Gaudi2 NIC-related Linux-driver access windows. It contains only preprocessor `#define` constants; there are no C functions, structs, inline helpers, conditional branches, or runtime statements in the visible range.

The visible span starts inside the `NIC1_UMR1_0_UNSECURE_DOORBELL0` triplet, then covers the tail of NIC1, all of NIC2 through NIC4, and the beginning of NIC5. Each register-window symbol usually appears as a triplet:

- `mm..._BASE`: absolute MMIO base address, emitted as an unsigned long long literal.
- `..._MAX_OFFSET`: upper offset bound for the window.
- `..._SECTION`: section size or aperture classification value used by consumers of this generated map.

The chunk boundaries are not semantic block boundaries. Line 27902 lacks the matching `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` from the previous chunk, and line 32833 contains only the base define for `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR`; its max-offset and section defines continue after this chunk.

## APIs

The exported API surface is the set of macro names available to driver code, firmware tooling, generated register validators, and debug utilities that include this header. The macros in this range are numeric constants, not callable APIs.

Major visible families:

- `NIC1_UMR1`, lines 27902-28125: UMR1 lane windows for NIC1 instances 0 through 14. Each instance exposes unsecure doorbells 0/1, completion queue CI windows 0/1, and a `SPECIAL` region. The first triplet is partial because its base define is before line 27902.
- `NIC1_QM`, `NIC1_QM1`, and `NIC1_QPC1`, lines 28126-28329: queue manager DCCM/ARC AUX windows, QMAN WR64 base-address registers 0 through 15, AXUSER, debug, CGM, special windows, then QPC DBFIFO CI update addresses 0 through 29 plus secure/privileged DBFIFO and AXUSER request/response windows.
- `NIC1_TMR`, `RXB`, `RXE0`, `RXE1`, `TXS`, `TXE`, `TXB`, `MSTR_IF`, `TX_AXUSER`, `SERDES`, `PHY`, `PRT1_MAC`, and `NIC1_MAC`, lines 28330-28728: timer, receive/transmit, master interface, physical/SerDes, port MAC AUX/core, RS-FEC, global stats, and per-channel MAC PCS/128/AN register windows.
- `NIC2`, lines 28729-29985; `NIC3`, lines 29986-31242; and `NIC4`, lines 31243-32499: complete repeated NIC blocks. Each includes UMR0, QM0/QPC0, UMR1, QM1/QPC1, TMR, RX/TX, master interface, SerDes/PHY, port MAC, and NIC MAC register windows.
- `NIC5`, lines 32500-32833: start of NIC5. This chunk covers UMR0 instances 0 through 14, QM DCCM0/ARC AUX0/QM0, and the start of QPC0 through `DBFIFO9_CI_UPD_ADDR_BASE`.

The address bands visible here progress by NIC group: NIC1 values are around `0x54A0000` through `0x54EAxxx`, NIC2 around `0x5500000` through `0x556Axxx`, NIC3 around `0x5580000` through `0x55EAxxx`, NIC4 around `0x5600000` through `0x566Axxx`, and NIC5 begins around `0x5680000`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated ordering of macro definitions:

1. A partial `NIC1_UMR1_0_UNSECURE_DOORBELL0` window continues from the previous chunk.
2. NIC1 completes UMR1 instance windows, then queue-manager, QPC, timer, RX/TX, master, PHY, port MAC, and MAC stats/channel windows.
3. NIC2, NIC3, and NIC4 repeat a full two-queue block pattern: UMR0/QM0/QPC0, UMR1/QM1/QPC1, then common TMR/RX/TX/MSTR/PHY/MAC families.
4. NIC5 begins with UMR0 and QM0/QPC0, but QPC0 continues into the next chunk.

Consumers are expected to select a macro by block name and register window, then combine the base with register offsets elsewhere. Any actual bounds checking, address translation, MMIO read/write sequencing, or security policy is outside this header chunk.

## State

This chunk defines compile-time constants only. It introduces no mutable global state, no local variables, no locks, no memory allocation, and no side effects.

The meaningful state encoded by the constants is hardware address-map metadata:

- Absolute base addresses for register windows.
- Maximum allowed offsets for those windows.
- Section or aperture sizing/classification values.
- Repeated instance indices for UMR and DBFIFO/CQ windows.
- Channel indices for MAC and RXE completion-queue AXUSER windows.

The repeated patterns imply hardware topology state: NIC2 through NIC4 have both UMR/QM/QPC pairings 0 and 1 in this range, while NIC5 only has the beginning of UMR0/QM0/QPC0 here. NIC1's UMR0/QM0/QPC0 content is mostly before this chunk, while UMR1/QM1/QPC1 content is visible here.

## Dependencies

Direct dependencies are minimal because these are self-contained macro constants. The important dependencies are consumers and adjacent generated definitions:

- Code including `gaudi2_blocks_linux_driver.h` depends on these exact macro names and numeric values for Gaudi2 register access.
- Register accessors elsewhere likely pair these `_BASE`, `_MAX_OFFSET`, and `_SECTION` values with per-register offsets from other ASIC register headers.
- Tooling or scripts that parse `mm*` prefixes may depend on the convention that base-address macros start with `mm`, while max-offset and section macros do not.
- The adjacent previous chunk is required to complete the first visible register-window triplet.
- The adjacent next chunk is required to complete the final visible `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR` triplet and the rest of NIC5.

There are no visible `#include` directives or type dependencies in this line range.

## Risks And Edge Cases

- The chunk begins and ends in the middle of logical register-window triplets. Any automated parser that assumes every visible block has exactly three defines will mis-handle `NIC1_UMR1_0_UNSECURE_DOORBELL0` and `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR` unless it merges adjacent chunks.
- The file appears generated and highly repetitive. Manual edits risk subtle address-map corruption, especially because adjacent NIC blocks are similar but not identical in base addresses, section values, and queue indices.
- Some final instance or special windows have shorter section values than the common pattern, such as `NIC1_UMR1_14_SPECIAL_SECTION 0x1180` and `NIC5_QM0_QMAN_WR64_BASE_ADDR15_SECTION 0x1880`. Consumers should not infer all repeated entries share one uniform section value.
- Prefix-count overlap can be misleading: `NIC*_RXE0` and `NIC*_RXE1` base/special windows interleave with many `RXE*_AXUSER_AXUSER_CQ*` windows. A parser that groups by only the first two underscore fields may report overlapping ranges even though each macro name is distinct.
- These constants encode MMIO/security-sensitive regions such as unsecure doorbells, secured/nonsecured AXUSER windows, privileged DBFIFO, and debug HBW/LBW windows. Wrong values can expose incorrect apertures or direct accesses to the wrong hardware block.
- Numeric literals use the `ull` suffix for bases, while offsets and sections are unsuffixed hex constants. Consumers should preserve integer widths where addresses exceed 32-bit assumptions in other contexts, even though these visible addresses still fit below 4 GiB.

## Unresolved Cross-Chunk References

- Previous chunk: must document the end of `NIC1_QPC0` and the missing `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` at line 27901.
- Next chunk: must document `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR_MAX_OFFSET`, `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR_SECTION`, later `NIC5_QPC0_DBFIFO*` entries, and the remainder of NIC5.
- Whole-file context: earlier and later chunks are needed to confirm whether this header has include guards, generation provenance comments, companion macro naming rules, and complete NIC0/NIC5+ coverage.
- Consumer context: this chunk does not show the code that validates `_MAX_OFFSET`, interprets `_SECTION`, or maps `mm..._BASE` constants into kernel MMIO operations.
