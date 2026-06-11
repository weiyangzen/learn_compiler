# Research: sources/bpf-next/drivers/scsi/bfa/bfad_bsg.h

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_bsg.h`
Purpose: defines the vendor BSG ABI for the driver: command numbers, payload structs, passthrough control blocks, and a simple payload-size validator macro.

Important symbols/configuration: the `IOCMD_*` enum is the stable command namespace consumed by `bfad_iocmd_handler()`. Each operation has a matching packed or fixed-layout struct such as `bfa_bsg_ioc_info_s`, `bfa_bsg_port_attr_s`, `bfa_bsg_flash_s`, `bfa_bsg_diag_*`, `bfa_bsg_fcpim_lunmask_*`, and `bfa_bsg_fcpt_s`. `struct bfa_bsg_data` is `#pragma pack(1)` and carries a userspace pointer plus payload length for ELS/CT passthrough. `bfad_chk_iocmd_sz()` enforces exact payload size equality.

Dependencies: imports public-ish internal BFA definitions from `bfa_defs.h` and `bfa_defs_fcs.h`, plus types from the kernel SCSI/FC world indirectly through included headers. Many struct members embed other service-level structs, so this header mirrors lower-layer ABI and layout assumptions.

Integration role: this header is the contract between userspace BSG clients and `bfad_bsg.c`. It also indirectly constrains compatibility because struct layouts, enum ordering, and exact-size checks must stay stable.

Risks: enum values are positional, so reordering would break userspace compatibility. Many structs include pointers (`buf_ptr`, `payload`) or large inline buffers; correctness depends on the C side ignoring stale pointer fields and using actual SG payloads/linear copies. `bfad_chk_iocmd_sz()` accepts only exact sizes, making forward/backward extensibility brittle. `#pragma pack(1)` around `bfa_bsg_data` creates strict layout dependence.

Study notes: treat this as ABI, not just an internal header. The fastest way to understand a command is: `IOCMD_*` here -> matching `bfad_iocmd_*` handler in `bfad_bsg.c`. The command families roughly mirror hardware service modules named in other BFA headers.
