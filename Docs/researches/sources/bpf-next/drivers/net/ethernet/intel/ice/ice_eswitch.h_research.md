# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.h

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.h`
- Purpose: public interface for ICE switchdev/eswitch support, with compile-time stubs when `CONFIG_ICE_SWITCHDEV` is off.
- Important symbols/config:
  - Declares attach/detach, mode control, representor update, queue control, VSI configuration, and datapath helper APIs.
  - `#ifdef CONFIG_ICE_SWITCHDEV` cleanly hides the implementation from non-switchdev builds.
- Dependencies: `net/devlink.h`, `devlink/port.h`, and ICE core types from transitive headers.
- Integration role: the rest of the driver can call these helpers without scattering `#ifdef`s.
- Risks:
  - The stub `ice_eswitch_mode_get()` returns `DEVLINK_ESWITCH_MODE_LEGACY` as the function return code instead of storing it in `*mode`; that likely works only because the legacy enum value is `0`, but it leaves the output parameter untouched.
  - Stub `ice_eswitch_port_start_xmit()` always returns `NETDEV_TX_BUSY`, so accidental use in non-switchdev builds would be problematic.
- Study notes: compare stub semantics carefully when tracing call sites; not all stubs preserve output-parameter behavior.
