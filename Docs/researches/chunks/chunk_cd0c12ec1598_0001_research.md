# Chunk Research: chunk_cd0c12ec1598_0001

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`  
Line range: 1-5381

## Scope

This chunk is the opening section of a generated Solarflare/Xilinx SFC MCDI protocol header. It contains no executable functions; its public surface is a large set of C preprocessor constants that describe firmware protocol versions, shared-memory layout, bit fields, command IDs, request/response payload layouts, event layouts, and enumerations used by the SFC network driver and firmware.

The chunk begins at the include guard and ends in the middle of the `MC_CMD_ETH_TECH` structure definition, after defining `MC_CMD_ETH_TECH_200GBASE_LR4_ER4_FR4`.

## APIs And Data Contracts

- Boot and shared memory constants:
  - `MC_FW_STATE_*`, `MC_FW_WARM_BOOT_OK`, `MC_FW_TEPID_BOOT_OK`, `MC_FW_RECOVERY_MODE_PCIE_INIT_OK`, and `MC_FW_BIST_INIT_OK` describe firmware reset/boot state bits.
  - `MC_SMEM_*` defines Siena MC shared memory offsets, PDU size, PTP time offset, and status dwords.
  - `MC_STATUS_DWORD_REBOOT`, `MC_STATUS_DWORD_ASSERT`, and `MC_FW_VERSION_IS_BOOTLOADER()` are status/version helpers.

- MCDI transport framing:
  - `MCDI_PCOL_VERSION` is `2`; the comments require drivers to support at least v0 and the current protocol.
  - `MCDI_HEADER_*` defines the 32-bit request/response header: command code, resync bit, data length, sequence number, epoch/error/response bits, and xflags.
  - `MCDI_HEADER_XFLAGS_EVREQ` requests event completion; `MCDI_HEADER_XFLAGS_DBRET` requests/signals early doorbell return.
  - `MCDI_CTL_SDU_LEN_MAX_V1`, `_V2`, and `MCDI_CTL_SDU_LEN_MAX` set payload maxima, with MCDI2 allowing 0x400 bytes.

- Command-number extension and boot ROM:
  - `MC_CMD_CMD_SPACE_ESCAPE_0` through `_7` reserve escape commands.
  - `SIENA_*`, `HUNT_*`, and `MEDFORD_*_BOOTROM_*_VEC` identify boot ROM copycode, recovery, and noflash vectors.
  - `MC_CMD_GET_VERSION_V0_SUPPORTED_FUNCS` describes the boot ROM MCDI v0 supported command bitmap.

- Error ABI:
  - `MC_CMD_ERR_*` maps public MCDI errors to Linux/POSIX-like numbers where possible and Solarflare-specific ranges around `0x1000`.
  - `MC_CMD_ERR_ARG_OFST` adds the v2 optional failing-argument index after the errno.
  - Proxy authorization is represented by `MC_CMD_ERR_PROXY_PENDING`, `MC_CMD_ERR_PROXY_INPROGRESS`, and `MC_CMD_ERR_PROXY_UNEXPECTED`, with a handle at `MC_CMD_ERR_PROXY_PENDING_HANDLE_OFST`.

- Common platform and MAE enums:
  - `PCIE_INTERFACE_*` names stable PCIe interface IDs, including `PCIE_INTERFACE_CALLER`.
  - `MC_CMD_CLIENT_ID_SELF` is the caller-client sentinel.
  - MAE definitions include field support statuses, conntrack VNI modes, match fields (`MAE_FIELD_*`), encapsulation types, mport end selection, counter types, null counter ID, table IDs, and table field IDs.
  - `TABLE_ID_*` and `TABLE_FIELD_ID_*` are not direct command payloads here, but they form the ABI used by later table-management and MAE commands.

- MCDI events:
  - `FSE_AZ_EV_CODE_MCDI_EVRESPONSE` and `MCDI_EVENT_*` define the 64-bit event format.
  - Event fields cover command completion, legacy and v2 link changes, port link/module changes, sensors, firmware alerts, FLR, TX/RX errors and flushes, PTP timestamps/faults, AOE/MUM/SUC faults, proxy request/response, early doorbell return, dynamic sensors, descriptor proxy state, mport journal changes, enum-ports changes, and artificial test events.
  - `MCDI_EVENT_CODE_*` enumerates the event type namespace. Several event comments explicitly tell drivers to call commands defined later or in other chunks when generation counters or journals change.

- Command payload definitions in this chunk:
  - `MC_CMD_READ32` (`0x1`) and `MC_CMD_WRITE32` (`0x2`) define direct MC memory access payloads. READ32 is privileged as admin despite being conceptually insecure for shmboot compatibility; WRITE32 remains `SRIOV_CTG_INSECURE`.
  - `MC_CMD_GET_BOOT_STATUS` (`0x5`) reports boot offset and watchdog/primary/backup flags.
  - `MC_CMD_GET_ASSERTS` (`0x6`) reports assertion state and saved CPU/register information; V2 adds MicroBlaze special function registers, V3 adds firmware build/version metadata.
  - `MC_CMD_LOG_CTRL` (`0x7`) controls log destination, including UART and event queue.
  - `MC_CMD_GET_VERSION` (`0x8`) has V0, base, EXT, and V2-V5 responses for firmware, SUC/CMC, FPGA, board, datapath, SoC, bundle, and validity flags.
  - `MC_CMD_PTP` (`0xb`) multiplexes many PTP operations via an input `CMD` opcode: enable/disable, transmit, read NIC time, status, adjust clock, synchronize, manufacturing tests, FPGA read/write, filters, clock source, PPS, attributes, timestamp corrections, time-event subscriptions, sync status, and sync timeout.
  - `MC_CMD_GET_BOARD_CFG` (`0x18`) exposes board type, subtype, control flags, MAC base/count/stride, capsule info, firmware subtype list, and similar board metadata.
  - `MC_CMD_DRV_ATTACH` (`0x1c`) records driver attach/preboot/subvariant/VI-spreading/link-change preferences and optional driver version, returning previous state and function flags.
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` share command ID `0x20`; `PORT_RESET` is deprecated, and `ENTITY_RESET` adds a flag for function resource reset.
  - `MC_CMD_PUTS` (`0x23`) is an insecure debug/string output command to UART and/or network port.
  - `MC_CMD_GET_PHY_CFG` (`0x24`) reports PHY presence, supported capabilities, port/channel, stats mask, name, media type, MMD mask, and revision. V2 accepts a `MAE_LINK_ENDPOINT_SELECTOR` target.
  - `MC_CMD_START_BIST` (`0x25`) starts PHY/serdes/MC/port/register BIST tests.
  - `MC_CMD_POLL_BIST` (`0x26`) returns BIST status and optional PHY- or memory-specific diagnostic payloads.
  - `MC_CMD_GET_LOOPBACK_MODES` (`0x28`) reports supported loopback bitmasks by link speed, with V2 adding 25G/50G/100G and V3 adding 200G.
  - `AN_TYPE`, `FEC_TYPE`, and the start of `MC_CMD_ETH_TECH` define structured 32-bit/16-byte representations for autonegotiation, FEC, and Ethernet technology identifiers.

## Control Flow

The file encodes protocol flow rather than executable control flow:

- MCDI requests are described as single outstanding request/response transactions through shared memory or events. The sequence number, response bit, error bit, and optional event-completion xflag define how host-side code should match replies to requests.
- Event completion flow is visible through `MCDI_EVENT_CODE_CMDDONE`, `MCDI_EVENT_CMDDONE_*`, and `MCDI_EVENT_LEVEL_{INFO,ERR}`. Error completion can also indicate firmware reboot when the data length is zero.
- Proxy authorization flow is represented by `MC_CMD_ERR_PROXY_PENDING`, `MCDI_EVENT_CODE_PROXY_REQUEST`, and `MCDI_EVENT_CODE_PROXY_RESPONSE`; drivers receiving pending authorization must wait for the proxy response and then resend or reject based on the response code.
- Early doorbell return flow is represented by `MCDI_HEADER_XFLAGS_DBRET` and `MCDI_EVENT_CODE_DBRET`; the command is accepted but not complete, allowing later completion through normal command-done signaling.
- PTP is an internal subcommand dispatcher: one command ID, `MC_CMD_PTP`, uses `MC_CMD_PTP_IN_CMD` to select the operation-specific request/response layouts.
- BIST is a two-step workflow: `MC_CMD_START_BIST` starts a selected test, and `MC_CMD_POLL_BIST` is repeatedly polled until `RUNNING`, `PASSED`, `FAILED`, or `TIMEOUT`.
- `MC_CMD_DRV_ATTACH` controls later event behavior: setting `WANT_V2_LINKCHANGES` causes firmware to send `MCDI_EVENT_CODE_LINKCHANGE_V2` and module-change events instead of legacy link-change events.
- Dynamic sensors, mport journals, descriptor proxy events, and enum-ports changes are notification-driven flows: event payloads carry generation/handle data and comments instruct drivers to refresh state using related commands.

## State And Invariants

- All offsets, lengths, low-bit numbers, and widths are ABI state. Consumers must treat them as packed firmware wire-format definitions, not as C structure layouts.
- Several fields alias the same offset with different semantic names, especially timestamp `seconds/major` and `nanoseconds/minor`, PTP event data, and old/new link-change formats. Correct interpretation depends on command version, event code, and reported time format.
- Variable-length payloads use generated `LEN(num)` and `NUM(len)` macros with separate MCDI v1 and MCDI2 maxima. Drivers must enforce the maximum matching the negotiated protocol.
- Many response variants are prefix-compatible but grow over time (`GET_ASSERTS`, `GET_VERSION`, `GET_LOOPBACK_MODES`, PTP attributes). Host code should gate parsing by returned length and validity flags.
- Bitmask enums are explicitly marked by comments such as `enum property: bitmask` or `bitshift`; the numeric values are bit positions in some cases and direct enum values in others. Mixing those interpretations is a recurring risk.
- Some null/sentinel values are all ones (`PCIE_INTERFACE_CALLER`, `MC_CMD_CLIENT_ID_SELF`, `MAE_COUNTER_ID_NULL`, firmware `ANY`, `MC_CMD_FW_DONT_CARE`) and must not be mistaken for valid object IDs.
- Privilege categories (`SRIOV_CTG_*`) are referenced per command but defined elsewhere. This chunk only binds command numbers to categories.

## Dependencies

- This header depends on the wider SFC driver MCDI encoding/decoding helpers to read/write fields using `_OFST`, `_LEN`, `_LBN`, and `_WIDTH`.
- Privilege category symbols such as `SRIOV_CTG_ADMIN`, `SRIOV_CTG_GENERAL`, `SRIOV_CTG_INSECURE`, `SRIOV_CTG_LINK`, and `SRIOV_CTG_ADMIN_TSA_UNBOUND` are external to this chunk.
- Several comments reference external design/spec documents, including `SF-123102-TC`, `SF-122927-TC`, `SF-116728-SW`, and `XN-200147-AN`; the header does not include those semantics beyond IDs and brief comments.
- `MAE_LINK_ENDPOINT_SELECTOR` is referenced by `GET_PHY_CFG_IN_V2` and `GET_LOOPBACK_MODES_IN_V2`, but its full structure definition is not visible as a standalone block in this chunk; only flattened target-field aliases are present here.
- Event and enum comments reference commands outside this line range: `MC_CMD_LINK_CTRL`, `MC_CMD_SET_MAC`, `MC_CMD_DYNAMIC_SENSORS_LIST`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_SET`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_COMMIT`, `MC_CMD_MAE_MPORT_READ_JOURNAL`, `MC_CMD_ENUM_PORTS`, `MC_CMD_TABLE_LIST`, and later MAE/table commands.

## Risks

- Generated-header churn is high risk for manual edits. Any hand change to offsets, lengths, or bit positions can silently break the host/firmware ABI.
- The file has many overlapping IDs and aliases:
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` both use `0x20`.
  - `MC_CMD_PTP_OP_GET_TIME_FORMAT` and `MC_CMD_PTP_OP_GET_ATTRIBUTES` both use opcode `0x16`.
  - Several bit definitions share bit positions for legacy/development compatibility, such as VI-spreading flags.
- Comments contain some stale or misleading wording, for example READ32/WRITE32 descriptions say "32byte words" while fields are 32-bit words; code should follow lengths, not prose.
- Some command payloads expose sensitive or dangerous operations (`WRITE32`, `PUTS`, FPGA read/write, clock adjustment, BIST/reset). Their safety depends on privilege checking outside this header.
- Drivers parsing `MC_CMD_POLL_BIST_OUT` must validate both output length and PHY type before consuming variant payloads, as explicitly documented in the command comment.
- Time handling is version-sensitive. PTP timestamps can be seconds/nanoseconds, major/minor, 32-bit or extended 64-bit major seconds, and may include sync-status flags in fields that otherwise carry minor timestamp bits.
- MAE/table field IDs are broad and only partially supported by firmware at runtime. Comments state that command responses such as `MC_CMD_TABLE_LIST` define actual support; callers must not assume every ID listed here is supported.
- The chunk ends mid-definition of `MC_CMD_ETH_TECH`; any analysis or generated bindings for Ethernet technology identifiers must include the next chunk before treating the enum/structure as complete.

## Unresolved Cross-Chunk References

- `MC_CMD_ETH_TECH` continues past line 5381; the remaining technology values, any `LBN/WIDTH` fields, and any sentinel values are in the next chunk.
- Link control, link state, MAC configuration, PHY stats, MAC stats, sensor commands, NVRAM commands, MAE commands, table commands, descriptor proxy commands, and enum-ports commands are referenced but defined later in the header.
- `MCDI_EVENT_LINKCHANGE_V2_FCNTL` points to `MC_CMD_SET_MAC/MC_CMD_SET_MAC_IN/FCNTL`, which is outside this chunk.
- Dynamic sensor events require `DYNAMIC_SENSORS_LIST` and related commands outside this chunk to resolve handles/generation counts.
- Port handle events require `MC_CMD_ENUM_PORTS` outside this chunk to map handles to network ports.
- MAE table IDs and field IDs require later `MC_CMD_TABLE_*` and `MC_CMD_MAE_*` definitions to understand allocation, insertion, deletion, capability discovery, and runtime support.
- Privilege category definitions and field access helper macros are not in this chunk, so this report cannot confirm enforcement behavior.
