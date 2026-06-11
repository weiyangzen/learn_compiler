# Research: sources/bpf-next/drivers/virt/acrn/ioeventfd.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/ioeventfd.c`
- Purpose: eventfd-backed notification layer for expected guest I/O requests in ACRN HSM.
- Important symbols/config: internal `struct hsm_ioeventfd`; helpers `acrn_ioeventfd_assign()`, `acrn_ioeventfd_deassign()`, `hsm_ioeventfd_match()`, and request handler `acrn_ioeventfd_handler()`.
- Dependencies: Linux `eventfd`, ACRN ioreq client/range APIs, and VM state from `acrn_vm`.
- Integration role: attaches eventfds to MMIO/PIO ranges, registers those ranges with an ACRN ioreq client, and signals the eventfd when matching guest write requests arrive.
- Risks: conflict detection is exact-match based on eventfd/address/type plus optional data matching; read accesses are silently completed with zero; matching allows registered range length to be larger than the request size; cleanup requires holding `ioeventfds_lock`.
- Study notes: `ACRN_IOEVENTFD_FLAG_DATAMATCH` is interpreted inversely to typical wildcard logic here: when the flag is absent, any data matches; initialization creates a dedicated non-default ioreq client named `ioeventfd-<vmid>`.
