# Research: sources/bpf-next/drivers/resctrl/mpam_internal.h

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/mpam_internal.h`
- Purpose: private data model, feature/quirk enums, helper APIs, and MPAM register/bitfield definitions shared by the MPAM driver sources.
- Important symbols: `struct mpam_msc`, `mpam_class`, `mpam_component`, `mpam_vmsc`, `mpam_msc_ris`, `mpam_props`, `mpam_config`, `msmon_mbwu_state`, and `mpam_resctrl_*` wrappers. `mpam_is_enabled()` is a static-branch gate. The header also defines monitor feature bits, quirk bits, and the full MMIO register layout/macros used by `mpam_devices.c`.
- Dependencies/config: architecture support comes from `linux/arm_mpam.h` and `asm/mpam.h`; resctrl-facing types are conditionally active behind `CONFIG_RESCTRL_FS`.
- Integration role: this is the ABI inside the driver subtree. `mpam_devices.c` fills these structures; `mpam_resctrl.c` consumes them.
- Risks/study notes: several invariants live only in comments here, especially lock ordering and which fields become immutable after enable. The packed-vs-nonpacked `mpam_props` behavior exists specifically to keep KUnit sanitization tests meaningful.
