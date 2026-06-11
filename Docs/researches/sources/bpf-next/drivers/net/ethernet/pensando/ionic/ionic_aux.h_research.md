# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.h`
Purpose: minimal declaration header for auxiliary bus registration helpers.

Important symbols/configuration: `ionic_auxbus_register()` and `ionic_auxbus_unregister()`.

Dependencies: `struct ionic_lif` from other headers.

Integration role: keeps auxbus hooks optional and separable from core netdev code.

Risks: none visible; it is intentionally thin.

Study notes: presence of only register/unregister declarations reinforces that reset and resource-sharing APIs are published through `ionic_api.h`, not this local header.
