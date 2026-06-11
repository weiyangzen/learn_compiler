# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si.h

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si.h`
- **Purpose:** Public internal header for system-interface backends/discovery code.
- **Important symbols/config:** `enum si_type`, `enum ipmi_addr_space`, `struct ipmi_match_info`, and especially `struct si_sm_io`, which abstracts register I/O, resource metadata, IRQ setup/cleanup hooks, slave address, and device linkage.
- **Dependencies:** Includes core IPMI, IRQ, and platform-device headers; declares cross-file functions such as `ipmi_si_add_smi()`, `ipmi_si_remove_by_dev()`, `ipmi_std_irq_setup()`, and init/shutdown hooks for platform/PCI/LS2K/parisc paths.
- **Integration role:** Contract between discovery/probe code and the main SI engine in `ipmi_si_intf.c`. Backends fill `si_sm_io`, then hand it to `ipmi_si_add_smi()`.
- **Risks:** `si_sm_io` is mutable during setup; some fields are input-only from probe code while others are backfilled by generic setup. Misunderstanding ownership of `io_setup`, `irq_setup`, or `addr_info` can break cleanup paths.
- **Study notes:** This header defines the layering: discovery code does addressing and low-level access wiring; `ipmi_si_intf.c` owns the state machine policy.
