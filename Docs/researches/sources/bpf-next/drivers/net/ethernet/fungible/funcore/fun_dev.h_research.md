# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_dev.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_dev.h`
- Purpose: public core-driver interface and main `struct fun_dev` definition for Fungible function drivers.
- Important symbols/config: doorbell field enums, admin/service callback typedefs, `struct fun_dev`, `struct fun_dev_params`, inline doorbell address helpers (`fun_db_addr`, `fun_sq_db_addr`, `fun_cq_db_addr`), and exported control helpers for admin commands, IRQ reservation, and service scheduling.
- Dependencies/integration: includes `fun_hci.h`; `funeth` embeds `struct fun_dev` as its base object and calls these APIs for device setup and admin transactions.
- Risks/study notes: `fun_dev` is shared mutable driver state spanning admin queue, IRQ manager, BAR mappings, and service work; callers must respect locking and lifecycle ordering established in `fun_dev.c`.
