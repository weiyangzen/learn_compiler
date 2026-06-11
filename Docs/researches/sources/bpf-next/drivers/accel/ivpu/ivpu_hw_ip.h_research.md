# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.h`
- Purpose: public interface for IP-block controls and IRQ helpers.
- Important symbols: declarations for host SS config, power/NOC enable, CPU boot, snoop/MMU setup, watchdog disable, IPC register access, IRQ clear/enable/disable, and 50xx fabric request override hooks.
- Dependencies/integration: called by `ivpu_hw.c`, IPC, and boot paths.
- Risks/study notes: header declares `ivpu_hw_ip_fabric_req_override_enable_50xx()` / `_disable_50xx()` but no implementation is visible in the provided subset.
