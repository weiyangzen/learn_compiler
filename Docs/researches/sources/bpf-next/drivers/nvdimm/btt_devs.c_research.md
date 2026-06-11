# Research: sources/bpf-next/drivers/nvdimm/btt_devs.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/btt_devs.c`
- Manages the `nd_btt` device object and its sysfs surface, plus BTT metadata validation/version probing before the runtime BTT block layer is attached.
- Key symbols are `__nd_btt_create`, `nd_btt_create`, `nd_btt_probe`, `nd_btt_arena_is_valid`, and `nd_btt_version`; sysfs attributes expose `sector_size`, `uuid`, `namespace`, `size`, and `log_zero_flags`. Dependencies include namespace-claim helpers, `nd_sb_checksum`, raw namespace reads, and region ID allocation.
- Integration role is the control-plane half of BTT: it creates/configures `struct nd_btt`, determines BTT v1.1 vs v2.0 by claim class and initial offset, and registers the device. Risks/study points are the version-dependent `initial_offset` semantics, checksum/signature/parent UUID validation as the gate for arena trust, and the narrow supported LBA-size list which constrains userspace configuration.
