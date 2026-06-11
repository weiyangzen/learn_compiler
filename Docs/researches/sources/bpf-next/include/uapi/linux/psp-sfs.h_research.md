# Research: sources/bpf-next/include/uapi/linux/psp-sfs.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psp-sfs.h`
- Purpose/integration: ioctl ABI for AMD Seamless Firmware Servicing package update/version queries through the PSP.
- Key symbols/deps: depends on `linux/types.h`; defines packed structs `sfs_user_get_fw_versions` and `sfs_user_update_package`, fixed buffer sizes, and `SFSIOCFWVERS` / `SFSIOCUPDATEPKG`.
- Risks/study notes: the API is narrow but opaque, with `blob` carrying firmware-defined content and status/error reporting split into standard errno plus `sfs_status`/`sfs_extended_status`.
