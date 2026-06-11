# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_bsg.h

Source group: `group-003221-5a9d0dc9d788`
Grouped report: `Docs/researches/groups/group-003221-5a9d0dc9d788_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_bsg.h`
- Purpose: shared kernel/userspace ABI for lpfc vendor BSG commands and for SLI_CONFIG mailbox payload layout used by passthrough tooling.
- Important symbols:
  - Vendor command IDs such as `LPFC_BSG_VENDOR_MBOX`, `LPFC_BSG_VENDOR_DIAG_MODE`, `LPFC_BSG_VENDOR_RAS_*`, `LPFC_BSG_VENDOR_GET_TRUNK_INFO`, `LPFC_BSG_VENDOR_GET_CGNBUF_INFO`.
  - Request/reply structs for CT event registration, mgmt response, diag mode/test, FW log, RAS config, forced link speed, trunk info, and congestion info.
  - `struct dfc_mbox_req`: mailbox passthrough header with `mbOffset`, in/out ext-word lengths, and multi-buffer session fields `extMboxTag/extSeqNum`.
  - `bsg_bf_get/set` macros and SLI_CONFIG layout structs (`lpfc_sli_config_hdr`, `lpfc_sli_config_emb0_subsys`, `lpfc_sli_config_emb1_subsys`).
- Configuration/protocol details:
  - Fixes mailbox payload size at `BSG_MBOX_SIZE == 4096`.
  - Documents the SLI_CONFIG restriction used by the implementation:
    - `EMB=0` plus MSEs, without HBD-carrying subcommands.
    - `EMB=1` for subcommands that may carry HBDs.
  - Encodes supported subsystem/opcode constants for COMN/FCOE non-embedded mailbox commands.
- Dependencies and integration:
  - Consumed directly by `lpfc_bsg.c` and intended for matching userspace tooling.
  - Duplicates bitfield accessor definitions from hardware headers because the user-visible ABI cannot include kernel-only internals.
- Risks:
  - ABI correctness depends on exact field layout and endian interpretation; there are no explicit packing annotations here, so compatibility assumes normal 32-bit field layout.
  - The duplicated bitfield definitions must stay in sync with kernel hardware headers.
  - Multi-buffer session semantics are implicit in `extMboxTag/extSeqNum`; misuse at userspace level will break mailbox sessions.
- Study notes:
  - Treat this header as the contract surface for the entire BSG implementation.
  - The `emb0` vs `emb1` split is the key to understanding why `lpfc_bsg.c` has separate MSE/HBD paths.
