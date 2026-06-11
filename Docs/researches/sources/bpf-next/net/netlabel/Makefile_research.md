# Research: sources/bpf-next/net/netlabel/Makefile

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netlabel/Makefile`
- Purpose: build graph for the NetLabel subsystem.
- Key symbols/config: always-built objects include `netlabel_user.o`, `netlabel_kapi.o`, domain hash/address list/mgmt/unlabeled/CIPSOv4; `netlabel_calipso.o` is conditionally built when IPv6 is enabled (`obj-$(subst m,y,$(CONFIG_IPV6))`).
- Dependencies/integration: `CONFIG_NETLABEL` Kconfig selection controls entering this directory; IPv6 object selection is forced to built-in style via `subst m,y,...`.
- Risks/study notes: the CALIPSO object’s condition is on `CONFIG_IPV6`, not a separate NetLabel option, so IPv6 capability affects binary composition directly.
