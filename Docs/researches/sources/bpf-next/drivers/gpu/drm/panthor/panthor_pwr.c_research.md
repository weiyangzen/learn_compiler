# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.c

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.c`
- Purpose: manages the Panthor `PWR_CONTROL` block: IRQ handling, host-issued reset, L2 power transitions, and delegation/retraction of shader/tiler domain control to the MCU.
- Important symbols:
  - `struct panthor_pwr` holds IRQ plumbing plus a `pending_reqs` bitmask guarded by `reqs_lock` and a waitqueue for command completion.
  - `panthor_pwr_irq_handler()` acks PWR IRQs, logs invalid/not-allowed commands, and wakes reset waiters.
  - `panthor_pwr_reset()` issues reset commands and waits for `PWR_IRQ_RESET_COMPLETED`.
  - Domain helpers (`get_domain_*`, `panthor_pwr_domain_transition()`, `delegate_domain()`, `retract_domain()`) abstract the register layout and state-machine polling.
  - `panthor_pwr_l2_power_on()` powers L2 and delegates shader/tiler domains to MCU; `panthor_pwr_l2_power_off()` retracts dependent domains and powers everything down in safe order.
- Dependencies/configuration:
  - Requires `panthor_hw_has_pwr_ctrl(ptdev)` support and register definitions from `panthor_regs.h`.
  - Uses platform IRQ named `"gpu"` for the power block.
- Integration role:
  - Bridges GPU runtime/reset flows with firmware power delegation.
  - Keeps host-side control for L2 but hands shader/tiler management to MCU when possible.
- Risks:
  - Ordering matters: retract before host power-off, delegate only when allowed bits are set.
  - Timeout paths only log and return errors; callers need to propagate or escalate correctly.
  - L2 delegation is explicitly prohibited.
- Study notes:
  - `PWR_STATUS_DOMAIN_ALLOWED/DELEGATED` bit semantics drive nearly all decisions here.
  - The code is conservative about hanging MCU cases by retracting domains back to host control before forcing power-off.
