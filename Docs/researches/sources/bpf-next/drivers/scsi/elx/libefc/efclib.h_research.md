# Research: sources/bpf-next/drivers/scsi/elx/libefc/efclib.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efclib.h`
Purpose: master internal ABI for libefc. It defines nearly all core data structures, constants, callback templates, and exported library APIs.

Important symbols/configuration: key structs are `efc`, `efc_domain`, `efc_nport`, `efc_remote_node`, `efc_node`, `efc_vport`, `efc_disc_io`, `efc_hw_sequence`, and `libefc_function_template`. It also defines topology enums, shutdown reasons, LS_ACC modes, timeouts, service-parameter lengths, and discovery/transport callback APIs.

Dependencies/integration: includes FC protocol headers, `efc_common.h`, and `sli4.h`. Every other libefc source file depends on this contract.

Risks/study notes: this header is the architectural map of the subsystem. Many comments describe ownership and lifecycle rules; they are worth reading because implementation spans multiple state machines and callbacks. There are a few comment/name inconsistencies (`send_plogi_acc` vs `send_ls_acc`, “Assosiated”, etc.), but the main value is understanding how transport hooks, protocol state, and hardware identifiers are coupled.
