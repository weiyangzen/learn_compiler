# Research: sources/bpf-next/net/xfrm/Makefile

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/Makefile`
- Purpose: maps Kconfig symbols to concrete XFRM object files and module composition.
- Important build logic: `obj-$(CONFIG_XFRM)` brings in the core pipeline (`xfrm_policy`, `xfrm_state`, `xfrm_input`, `xfrm_output`, `xfrm_device`, `xfrm_nat_keepalive`, etc.); optional files are added for algorithms, user ABI, compat, IPComp, interface, IPTFS, and ESP-in-TCP.
- BPF-specific detail: `xfrm_interface_bpf.o` is only linked when `CONFIG_XFRM_INTERFACE` is enabled and BTF debug info is present, with separate handling for built-in vs module builds; `xfrm_state_bpf.o` depends on `CONFIG_DEBUG_INFO_BTF`.
- Integration role: this is the concrete wiring between Kconfig feature selection and the runtime subsystem surface.
- Risks/study notes: interface BPF helpers silently disappear without BTF config, so feature availability is not just `CONFIG_XFRM_INTERFACE`; verify build mode and debug-info config when studying helper registration.
