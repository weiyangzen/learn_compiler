# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_devlink.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_devlink.h`
Purpose: tiny devlink integration header for the Fungible `funeth` driver. It exposes allocation, registration, and teardown hooks around `struct devlink`.

Important symbols/configuration:
- `fun_devlink_alloc(struct device *dev)`
- `fun_devlink_free(struct devlink *devlink)`
- `fun_devlink_register(struct devlink *devlink)`
- `fun_devlink_unregister(struct devlink *devlink)`

Dependencies:
- Linux `devlink` core via `<net/devlink.h>`.
- Implementation is elsewhere; this header is only the public local contract.

Integration role:
- Used by probe/remove flow to wrap the driver-private object in a devlink instance before device enable and port creation.

Risks:
- API is minimal, so lifetime ordering matters externally: alloc/register must pair with unregister/free around device enable/disable.

Study notes:
- Read alongside `funeth_main.c` to see actual ordering and ownership of `devlink_priv()` and port registration.
