# Chunk Research: chunk_c103fb2b5ad7_0001

Source: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`  
Line range: 1-5897

## Scope

This chunk is the opening section of the generated MCDI protocol header for Solarflare/Xilinx Siena-family network controllers. It defines the protocol envelope, firmware boot/shared-memory constants, event formats, error code space, and command/request/response layouts from early boot/debug commands through the beginning of `MC_CMD_REBOOT_MODE`. There is no executable C control flow in this range; the exported API is a large set of preprocessor constants consumed by MCDI marshalling, event decoding, driver attach, link management, PTP, statistics, WoL, NVRAM, and reboot code elsewhere.

## APIs And Protocol Surface

- Header guard and licensing establish `MCDI_PCOL_H` as a public include contract.
- Firmware boot/shared-memory API:
  - `MC_FW_STATE_*`, `MC_FW_WARM_BOOT_OK`, `MC_FW_TEPID_BOOT_OK`, `MC_FW_RECOVERY_MODE_PCIE_INIT_OK`, and `MC_FW_BIST_INIT_OK` describe reset/boot state bits.
  - `MC_SMEM_*_DOORBELL_OFST`, `MC_SMEM_*_PDU_OFST`, `MC_SMEM_PDU_LEN`, PTP time/status offsets, and reboot/assert status dwords describe Siena MC shared-memory layout.
  - `MC_FW_VERSION_IS_BOOTLOADER()` identifies bootloader version encodings.
- MCDI framing API:
  - `MCDI_PCOL_VERSION` is `2`; comments require drivers to support v0 plus current protocol.
  - `MCDI_HEADER_*` defines the 32-bit request/response header fields: command code, resync, datalen, sequence, epoch, error, response, and extended flags.
  - `MCDI_HEADER_XFLAGS_EVREQ` requests event completion; `MCDI_HEADER_XFLAGS_DBRET` requests early doorbell return.
  - `MCDI_CTL_SDU_LEN_MAX_V1`, `_V2`, and aggregate max distinguish v1 252-byte payloads from MCDI2 1024-byte payloads.
- Error API:
  - Standard errno-like `MC_CMD_ERR_*` values are defined, plus MCDI-specific values for v-adaptors, EVB/vswitch/vport, proxy authorization, privilege, filters, clocks, queues, PCIe/datapath loss, allocated VIs/PIO buffers, and v2 argument-offset reporting.
  - `MC_CMD_ERR_PROXY_PENDING_HANDLE_OFST`, `MC_CMD_ERR_CODE_OFST`, and `MC_CMD_ERR_ARG_OFST` define error payload offsets.
- Command-number extension:
  - `MC_CMD_CMD_SPACE_ESCAPE_0` through `_7` reserve escape commands.
- Boot ROM vectors:
  - Siena/Hunt/Medford copycode, recovery/noflash, and Medford real noflash vectors are exported.
  - `MC_CMD_GET_VERSION_V0_SUPPORTED_FUNCS` declares boot ROM supported functions.
- Event APIs:
  - `MCDI_EVENT` is the primary 8-byte event layout. It defines common continuation, level, source, event-code, and data fields, then overlays command-done, link-change, sensor, firmware alert, FLR, TX/RX errors and flushes, PTP, AOE, MUM, proxy, DBRET, SUC, V2 link/module, dynamic sensor, descriptor proxy, and test events.
  - `FCDI_EVENT` and `FCDI_EXTENDED_EVENT_PPS` define FPGA-controller event formats, including reboot/assert, DDR tests, link state, timed reads, PPS, PTP, ECC, port mapping, boot result, and extended PPS timestamp arrays.
  - `MUM_EVENT` defines MUM reboot/assert/sensor/QSFP LASI events and PHY flag/technology overlays.
- Command APIs defined in this chunk:
  - Boot/debug/memory: `MC_CMD_READ32`, `WRITE32`, `COPYCODE`, `SET_FUNC`, `GET_BOOT_STATUS`, `GET_ASSERTS` including V2/V3 assertion data, `LOG_CTRL`, `GET_VERSION` including extended/V2 adapter-component version data.
  - Time/PTP: `MC_CMD_PTP` with operation-specific input/output layouts for enable/disable/transmit, NIC time read, status, adjust, synchronize, manufacturing tests, debug, FPGA read/write, clock offset/frequency adjustment, VLAN/UUID/domain filters, clock source, PPS enable, time format/attributes, timestamp corrections, time event subscription, and sync status.
  - Register and board access: `CSR_READ32`, `CSR_WRITE32`, `HP`, `STACKINFO`, `MDIO_READ`, `MDIO_WRITE`, `DBI_WRITE`, port read/write 32/128, capabilities, board config, `DBI_READX`, random seed, LTSSM history.
  - Driver/resource state: `DRV_ATTACH` with V2 driver version and extended function flags, `SHMUART`, deprecated `PORT_RESET`, replacement `ENTITY_RESET`, `PCIE_CREDITS`, `RXD_MONITOR`, `PUTS`.
  - PHY/BIST/link/MAC: `GET_PHY_CFG`, `START_BIST`, `POLL_BIST`, `FLUSH_RX_QUEUES`, `GET_LOOPBACK_MODES` plus V2, `AN_TYPE`, `FEC_TYPE`, `GET_LINK` plus V2, `SET_LINK` plus V2 module sequence, `SET_ID_LED`, `SET_MAC` plus extended controls and V2 output MTU, `PHY_STATS`, and `MAC_STATS` with V1-V4 statistic spaces.
  - Virtualization/data movement/WoL: `SRIOV`, `MEMCPY_RECORD_TYPEDEF`, `MEMCPY`, `WOL_FILTER_SET`, `WOL_FILTER_REMOVE`, `WOL_FILTER_RESET`, `SET_MCAST_HASH`.
  - NVRAM and reboot/scheduler: `NVRAM_TYPES`, `NVRAM_INFO` plus V2, `NVRAM_UPDATE_START` plus V2, `NVRAM_READ` plus V2, `NVRAM_WRITE`, `NVRAM_ERASE`, `NVRAM_UPDATE_FINISH` plus V2 verification result codes, `REBOOT`, `SCHEDINFO`, and the start of `REBOOT_MODE`.

## Control Flow

The comments describe the MCDI transaction flow:

- A client writes a request header and optional payload into MC shared memory, rings a doorbell, and must wait for exactly one response before sending the next request.
- Completion may arrive by shared-memory response for all commands or by event for commands using `MCDI_HEADER_XFLAGS_EVREQ`.
- Command-done events reuse standard MCDI header fields for sequence, datalen, and errno, so event handlers must correlate by sequence and detect reboot/error cases.
- DBRET splits command acceptance from command completion: `XFLAGS_DBRET` and `MCDI_EVENT_CODE_DBRET` allow new commands before the original background operation completes.
- Proxy authorization is asynchronous: `MC_CMD_ERR_PROXY_PENDING` returns a handle; the driver waits for `MCDI_EVENT_CODE_PROXY_RESPONSE` and resends if authorized.
- Several commands explicitly imply multi-step driver flows:
  - PTP enable/configuration, event subscription, synchronization, timestamp correction, and status queries share common `CMD` and `PERIPH_ID` fields and are selected by operation code.
  - `START_BIST` starts tests and `POLL_BIST` retrieves completion and device-specific result payloads.
  - RX queue flush requests return before flush completion; the driver must wait for flush events.
  - `DRV_ATTACH` sets or queries driver-attached/preboot/subvariant/link-change preferences; later `GET_CAPABILITIES` is referenced as the confirmation step for requested datapath firmware.
  - NVRAM update flow is lock-like: `NVRAM_UPDATE_START`, optional read/write/erase, then `NVRAM_UPDATE_FINISH`; V2 finish can run verification in the background and return/poll verification status.
  - `REBOOT` intentionally returns an error-style response with `ERR=1` and `DATALEN=0`, so normal response handling must treat that pattern specially.

## State And Data Models

- Persistent protocol state includes MCDI sequence numbers, payload lengths, response/error bits, event levels, continuation bits, source IDs, command codes, and completion mode flags.
- Shared-memory state covers per-port doorbells, PDUs, PTP time, status words, reboot/assert markers, and boot-mode/warm/tepid/recovery/BIST bits.
- Firmware identity state includes firmware versions, supported-function bitmasks, component build IDs, build timestamps, security levels, build names, board identity, SUC/CMC/FPGA/board extension flags, and assertion snapshots.
- Link/PHY state includes advertised capabilities, link partner capabilities, speeds, loopback modes, flow control, MAC faults, module/PMD readiness, FEC/AN type, media/MMD information, BIST results, and extended PMD/PCS/FEC lock flags.
- PTP state includes clock format, 32-bit or extended major/minor time fields, frequency adjustment formats, PPS/subscription state, synchronization status, timestamp corrections, manufacturing test counters, and optional 64-bit seconds capabilities.
- Statistics state includes PHY sparse counters and MAC DMA/no-DMA counter arrays. MAC stats are versioned by counter-space size: base `MC_CMD_MAC_NSTATS`, then V2 FEC counters, V3 CTPIO counters, and V4 RXDP counters.
- Virtualization/resource state includes SR-IOV enablement, VI base/scale, VF counts, driver attach flags, trusted/link-control/primary function flags, and function resource reset.
- NVRAM state includes partition type bits, partition size/erase/write size, protection/TLV/CRC/CMAC/A-B/read-only flags, physical backing identifiers, A/B target read modes, update lock semantics, and secure verification result codes.
- WoL state includes filter IDs, simple/structured filter mode, magic/Windows magic/IPv4 SYN/IPv6 SYN/bitmap/link filter payloads, and reset masks for wake filters versus lights-out offloads.

## Dependencies

- This header depends on bitfield accessor conventions used elsewhere in the driver: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_LO_OFST`, `_HI_OFST`, `_NUM`, `_LENMIN`, `_LENMAX`, `_LEN(num)`, and `*_NUM(len)` macros are not used directly here but are intended for generated marshalling code/macros.
- Privilege category constants such as `SRIOV_CTG_ADMIN`, `SRIOV_CTG_GENERAL`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_LINK` are referenced but not defined in this chunk.
- Many comments reference commands and structures outside this chunk, including `MC_CMD_GET_CAPABILITIES`, `MC_CMD_GET_MAC_ADDRESSES`, `MC_CMD_NVRAM_METADATA`, `MC_CMD_SENSOR_INFO`, `MC_CMD_SET_MAC_IN/FCNTL`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_SET`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_COMMIT`, and later sensor/lights-out/workaround commands.
- Several constants reference platform documents or firmware behavior, for example SF-109306-TC for MAC stats generation handling, SF-116728-SW for SUC chip IDs, SF-119495-PD for l3xudp firmware, and SF-122927-TC for descriptor proxy events.
- Consumers must understand little-endian payload layout and event big-endian UART distinction noted in the comments; this header only supplies offsets and masks.

## Risks And Edge Cases

- Because this is generated protocol ABI, small offset/length/enum changes can break host-firmware compatibility; duplicated aliases must be preserved carefully.
- Some command IDs are aliases or evolved replacements:
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` both use command `0x20`.
  - `MC_CMD_PTP_OP_GET_TIME_FORMAT` and `MC_CMD_PTP_OP_GET_ATTRIBUTES` both use operation `0x16`.
  - Some attach flags reuse bit positions, such as RX VI spreading inhibit and TX-only spreading at bit 5.
- Variable-length payload macros require correct bounds handling across MCDI v1 and MCDI2; many max counts differ between 252-byte and 1020-byte payloads.
- Commands marked `INSECURE` or admin-only expose memory/register/NVRAM operations; callers must enforce privilege categories and firmware-side checks.
- Event decoding has many overlays on the same 32-bit data field; handlers must branch by event code before interpreting fields.
- Link and PTP fields preserve older Siena semantics while adding Huntington/Medford/Riverhead variants; drivers must check returned length/capability bits before using extended fields.
- BIST output parsing is explicitly type- and length-dependent; callers must fall back to the generic result if they cannot parse a PHY-specific payload.
- MAC stats generation handling is subtle: legacy and extended buffers place `GENERATION_END` differently depending on DMA length.
- NVRAM update V2 verification can exceed normal MCDI timeout and hold partition locks until background processing completes; callers need polling/error handling for `PENDING` and failure result codes.
- `REBOOT` intentionally uses an unusual response pattern, so generic error paths may misreport expected reboot behavior if they ignore the command context.
- The chunk ends mid-definition of `MC_CMD_REBOOT_MODE`; its output layout and subsequent commands are outside the requested range.

## Unresolved Cross-Chunk References

- `MC_CMD_REBOOT_MODE` continues after line 5897 with remaining enum values and response layout.
- Sensor commands begin shortly after this range (`MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`) and are referenced by event/state macros here but not fully visible in this chunk.
- Later NVRAM helpers (`MC_CMD_NVRAM_TEST`, `MC_CMD_NVRAM_PARTITIONS`, `MC_CMD_NVRAM_METADATA`) are referenced or implied but not included.
- Capability commands and constants (`MC_CMD_GET_CAPABILITIES`, `SET_MAC_ENHANCED`, PM/RXDP capability flags, PTP capabilities) are referenced by comments and field semantics but defined later or elsewhere.
- Descriptor proxy command definitions are not in this chunk, while descriptor proxy events are included here.
- The driver-side marshalling macros/functions that consume these offsets are outside this header chunk, so actual call sites, locking behavior, and endian conversions require other source chunks.
