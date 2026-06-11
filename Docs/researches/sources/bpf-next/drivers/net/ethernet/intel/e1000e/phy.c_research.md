# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.c`
- Purpose: main PHY control/diagnostic implementation for `e1000e`; it handles MDIO register access, per-PHY-family setup, autonegotiation, forced speed/duplex, cable diagnostics, polarity checks, power state transitions, resets, and special page/addressing schemes for BM/HV-era PHYs.
- Important symbols: low-level accessors `e1000e_read_phy_reg_mdic`/`e1000e_write_phy_reg_mdic`; family wrappers for M88/IGP/BM/HV/Kumeran; setup paths such as `e1000e_copper_link_setup_m88`, `_igp`, `_82577`; link orchestration `e1000e_setup_copper_link`; diagnostics `e1000e_get_phy_info_*`, `e1000e_get_cable_length_*`, `e1000e_check_downshift`; reset/power functions `e1000e_phy_hw_reset_generic`, `e1000e_phy_sw_reset`, `e1000_power_{up,down}_phy_copper`.
- Dependencies: relies heavily on `struct e1000_hw`/`hw->phy.ops` callbacks, `e1e_rphy`/`e1e_wphy`, CSR access macros like `er32`/`ew32`, register/bit definitions from headers, Linux sleep/delay helpers, and ethtool-visible PHY state fields in `struct e1000_phy_info`.
- Integration role: this is the PHY-side state machine behind link bring-up and maintenance; higher driver layers select an ops table per MAC/PHY type and then use these routines to abstract large hardware differences across Intel copper PHY generations.
- Hardware-modeling detail: BM/HV accesses encode page+register into synthetic offsets and then decode them with helpers like `BM_PHY_REG_PAGE`, `BM_PHY_REG_NUM`; wakeup page `800` and HV debug pages use nonstandard address/data opcodes or debug ports rather than plain paged MDIO.
- Risks: many paths depend on exact delay timing, sticky status semantics, page/address side effects on `hw->phy.addr`, and optional semaphore ownership (`locked`/`page_set` variants). A missed restore/release or wrong page selection would corrupt later MDIO accesses.
- Another risk area: several init/reset scripts ignore intermediate return values (`e1000e_phy_init_script_igp3` writes many magic constants without checking each result), which matches low-level bring-up style but makes partial-failure diagnosis hard.
- Study notes: track the call layering from generic MDIC access up through family wrappers, then compare autoneg vs forced-speed flows. The BM/HV wakeup/debug access helpers are the most specialized logic in the file.
