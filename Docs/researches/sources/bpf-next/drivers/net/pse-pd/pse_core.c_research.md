# Research: sources/bpf-next/drivers/net/pse-pd/pse_core.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/pse-pd/pse_core.c`
- Purpose: Common Ethernet PSE framework that turns controller callbacks into regulators, PSE controls, power-domain budgeting, IRQ-driven notifications, and ethtool-facing control/status operations.
- Important symbols/configuration: Core objects `struct pse_control` and `struct pse_power_domain`, controller registration APIs `pse_controller_register`/`devm_pse_controller_register`, regulator ops `pse_pi_ops`, software power-control logic (`pse_pw_d_is_sw_pw_control`, `_pse_pi_delivery_power_sw_pw_ctrl`), IRQ helper `devm_pse_irq_helper`, and exported ethtool helpers `pse_ethtool_get_status`, `pse_ethtool_set_config`, `pse_ethtool_set_pw_limit`, `pse_ethtool_set_prio`.
- Dependencies: Device tree parsing for PSE PI/pairset topology, regulator framework, ethtool/netlink notification APIs, PHY attachment tracking, xarray for power-domain IDs, kfifo/workqueue for deferred notifications, and controller-supplied `pse_controller_ops`.
- Integration role: This is the subsystem glue. Hardware drivers provide PI-level callbacks; the core registers one regulator per PI, groups PIs into shared power domains by parent supply, manages software/static/dynamic budget policies, and exposes controls to other kernel subsystems and userspace.
- Risks/study notes: Power-budget behavior is the key design point. Static policy may forcibly disable lower-priority PIs to satisfy a new request; disabled/dynamic modes can switch to software-managed enable flow if IRQ reporting exists. There is substantial state duplication between hardware state and `admin_state_enabled`/`isr_pd_detected`, so studying enable/disable/IRQ paths together is important. `__pse_pw_d_release` unlocks `pse_pw_d_mutex` itself via `kref_put_mutex`, which is subtle but intentional.
