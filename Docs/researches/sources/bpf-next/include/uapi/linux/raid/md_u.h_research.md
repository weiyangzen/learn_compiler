# Research: sources/bpf-next/include/uapi/linux/raid/md_u.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/raid/md_u.h`
- Purpose/integration: userspace ioctl API for configuring and querying MD RAID arrays.
- Key symbols/deps: defines version constants, ioctl numbers for status/configuration/run/stop operations, and user-visible structs `mdu_version_t`, `mdu_array_info_t`, `mdu_disk_info_t`, `mdu_start_info_t`, `mdu_bitmap_file_t`, `mdu_param_t`.
- Risks/study notes: this is the control-plane counterpart to `md_p.h`; many fields are `int`/`unsigned int` rather than fixed-width types, so old ABI assumptions matter; some commands are explicitly obsolete or historical.
