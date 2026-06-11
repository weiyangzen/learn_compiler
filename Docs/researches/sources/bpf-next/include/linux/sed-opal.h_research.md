# Research: sources/bpf-next/include/linux/sed-opal.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/sed-opal.h`
- Purpose: core public kernel API for TCG Opal self-encrypting drive support.
- Important symbols/configuration: defines opaque `struct opal_dev`, transport callback type `sec_send_recv`, lifecycle APIs `init_opal_dev()` / `free_opal_dev()`, suspend-unlock helper, ioctl dispatch `sed_ioctl()`, and command classifier `is_sed_ioctl()`. `CONFIG_BLK_SED_OPAL` controls real support; otherwise helpers are inert stubs and `is_sed_ioctl()` is always false.
- Dependencies/integration/risk/study notes: depends on UAPI Opal ioctl definitions and a caller-supplied security send/receive transport. Risks are ioctl surface breadth, config-gated false negatives from `is_sed_ioctl()`, and opaque device lifetime management. Study `sec_send_recv` plus the recognized ioctl list first; that is the integration boundary.
