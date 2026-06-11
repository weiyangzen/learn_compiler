# Research: sources/bpf-next/net/mptcp/mptcp_pm_gen.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/mptcp_pm_gen.c`
- Purpose: auto-generated generic-netlink policy and ops table for the MPTCP path-manager userspace API.
- Important symbols/config: `mptcp_pm_address_nl_policy` defines the nested endpoint schema; per-command policy tables cover add/del/get/flush/set-limits/get-limits/set-flags/announce/remove/subflow-create/subflow-destroy; `mptcp_pm_nl_ops[11]` binds commands to handlers.
- Dependencies: generated from `Documentation/netlink/specs/mptcp_pm.yaml`, uses `uapi/linux/mptcp_pm.h`, and expects handler implementations elsewhere.
- Integration role: stable parsing/validation layer between generic netlink and PM control code.
- Risks/study notes: every op uses `GENL_DONT_VALIDATE_STRICT`, so handler-side validation still matters; generated file should not be manually edited and effectively forms part of the userspace ABI.
