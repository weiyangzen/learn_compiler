## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

This chunk is the start of a large Solarflare/Xilinx SFC NIC Management Controller Diagnostic Interface protocol header. It is ABI-style C preprocessor data: command IDs, message lengths, offsets, bit positions, enum values, and protocol constants used by driver code to construct and parse MCDI requests, responses, and firmware events.

Purpose and role:
- Defines MCDI protocol versioning, request header layout, event layout, shared-memory offsets, boot ROM vectors, error codes, firmware states, and many command payload schemas.
- Acts as a source-level ABI contract between Linux driver code and NIC firmware/management controller firmware.
- The visible chunk covers early/general commands such as `READ32`, `WRITE32`, `GET_BOOT_STATUS`, `GET_ASSERTS`, `LOG_CTRL`, `GET_VERSION`, `PTP`, board/PHY configuration, driver attach, reset, BIST, and loopback discovery.
- Later driver code will likely use these macros with generic packed-buffer helpers to read/write fields by byte offset and bit number.

Important symbols and configuration:
- `MCDI_PCOL_VERSION 2`, `MCDI_CTL_SDU_LEN_MAX_V1 0xfc`, `MCDI_CTL_SDU_LEN_MAX_V2 0x400`.
- `MCDI_HEADER_*` defines the 32-bit request/response header: command code, resync, data length, sequence, epoch/error/response flags, and extended flags such as `MCDI_HEADER_XFLAGS_EVREQ` and `MCDI_HEADER_XFLAGS_DBRET`.
- `MCDI_EVENT_*` defines the 8-byte event format and many event codes, including command completion, link changes, reboot, PTP, proxy authorization, dynamic sensors, descriptor proxy, and port/module change events.
- `MC_CMD_ERR_*` maps firmware errors to Linux/POSIX-like errno values plus Solarflare-specific ranges.
- `MC_CMD_*` command IDs are paired with `_IN_LEN`, `_OUT_LEN`, `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, and variable-length helper macros.
- `MC_CMD_0x*_PRIVILEGE_CTG` assigns privilege categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_ADMIN_TSA_UNBOUND`; those category macros are not defined in this chunk.
- The MAE/table sections define hardware offload/table identifiers such as `MAE_FIELD_*`, `TABLE_ID_*`, and `TABLE_FIELD_ID_*`.

Dependencies:
- This file depends on external code knowing how to interpret `_OFST`, `_LEN`, `_LBN`, and `_WIDTH` macros; no accessor functions are visible in the chunk.
- Privilege category names are referenced but not defined here.
- Several comments refer to structures or commands outside the chunk, for example `MAE_LINK_ENDPOINT_SELECTOR`, `MC_CMD_CAPABILITIES`, `MC_CMD_GET_CAPABILITIES`, `MC_CMD_SET_MAC`, `MC_CMD_NVRAM_METADATA`, and many later command definitions.

Risks:
- This is binary protocol surface: changing numeric values, offsets, lengths, or bit positions can silently break driver/firmware compatibility.
- Many schemas have versioned variants (`GET_VERSION_V2` through `V5`, `GET_ASSERTS_OUT_V2/V3`, PTP V2 forms, loopback V2/V3). Callers must validate returned output length before reading newer fields.
- Several fields alias the same offset with different semantic names depending on time format, platform, or command variant; misuse can produce correct-looking but wrong decoded values.
- Variable-length macros rely on exact length arithmetic, e.g. `LEN(num)` and `*_NUM(len)`; malformed lengths can cause truncated or overread parsing if caller validation is weak.
- Some commands are explicitly insecure or admin-only, including memory read/write and UART/network string output.
- Comments note deprecated commands and fields; new code should prefer the replacement commands where visible, such as `ENTITY_RESET` over `PORT_RESET`.

Study notes:
- Treat this file as protocol schema, not normal implementation code.
- Read command blocks as: command ID, privilege category, input layout, output layout, then versioned alternatives.
- For event handling, start with `MCDI_EVENT_CODE_*`, then decode the `DATA` and `SRC/PTP_DATA` fields according to the code.
- For PTP, pay close attention to time format and capability discovery through `MC_CMD_PTP_OP_GET_ATTRIBUTES`; seconds/nanoseconds and major/minor encodings share offsets.
- For link/PHY features, distinguish legacy speed capability bitmasks from newer technology/FEC/AN type structures.
- For research beyond this chunk, the next useful files would be the driver MCDI helper/accessor implementation and callers that issue `MC_CMD_*` requests.
