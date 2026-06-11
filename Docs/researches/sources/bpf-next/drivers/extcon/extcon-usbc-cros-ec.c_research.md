# Research: sources/bpf-next/drivers/extcon/extcon-usbc-cros-ec.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-usbc-cros-ec.c`
Purpose: ChromeOS EC-backed USB-C extcon driver that queries EC PD state and publishes USB device/host plus DisplayPort state and properties.

Important symbols/configuration:
- `struct cros_ec_extcon_info` caches current data role, power role, DP enablement, USB3 mux enablement, power type, EC port ID, and an EC notifier block.
- `cros_ec_pd_command()` is a generic EC command wrapper used by all PD queries.
- Query helpers:
  - `cros_ec_usb_get_power_type()`
  - `cros_ec_usb_get_pd_mux_state()`
  - `cros_ec_usb_get_role()`
  - `cros_ec_pd_get_num_ports()`
- `extcon_cros_ec_detect_cable()` is the main translator from EC PD state to extcon state/properties. It suppresses `EXTCON_USB` for “wall wart” charger cases even if the EC reports UFP data role.
- `extcon_cros_ec_event()` listens for EC host events `PD_MCU` and `USB_MUX` and re-runs detection.

Dependencies/integration:
- Depends on ChromeOS EC core, EC command structs from `cros_ec_commands.h`, EC transport from `cros_ec_proto.h`, and extcon property support for VBUS, Type-C polarity, SS, and DP HPD.
- Uses DT property `google,usb-port-id` or platform device ID to choose the EC port.

Risks:
- All state is polled from the EC on each relevant event; if EC event delivery is missed, state may remain stale until resume or another event.
- The “wall wart” filter is heuristic and explicitly incomplete per comment; some USB-C chargers/peripherals may be miscategorized.
- HPD handling is edge-like: when only `hpd` changes, it updates only the DP property without rewriting the rest of state.

Study notes:
- This driver is more policy-heavy than most extcon drivers here because the EC already abstracts low-level detection; the Linux side mostly converts EC PD roles/mux flags into extcon semantics.
- It is also one of the few extcon drivers here that exports DisplayPort state and HPD.
