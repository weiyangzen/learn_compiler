# Research: sources/bpf-next/samples/bpf/tc_l2_redirect_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tc_l2_redirect_user.c`
- Purpose: tiny userspace utility that updates the pinned `tun_iface` array map with the selected tunnel interface index.
- Key pieces: parses `-U <pinned-map>` and `-i <ifindex>`, opens the pinned object with `bpf_obj_get()`, then writes key `0` via `bpf_map_update_elem()`.
- Integration/risk/study notes: intended to be called from `tc_l2_redirect.sh` after the pinned map exists; there is no validation of map type/value size beyond kernel-side rejection; the `getopt` string includes unused `F:` and help text mentions `-h`, but no explicit `-h` case exists.
