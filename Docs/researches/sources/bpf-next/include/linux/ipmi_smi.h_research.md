# Research: sources/bpf-next/include/linux/ipmi_smi.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipmi_smi.h`
Purpose: contract between low-level IPMI SMI drivers and the IPMI message handler core. Important symbols: `enum ipmi_smi_msg_type`, `struct ipmi_smi_msg`, `struct ipmi_smi_handlers`, `struct ipmi_device_id`, `ipmi_demangle_device_id()`, SMI registration (`ipmi_add_smi()`, `ipmi_unregister_smi()`), and reporting hooks like `ipmi_smi_msg_received()`. Dependencies: IPMI core headers, platform device support, procfs, and message definitions; it integrates hardware-facing transport drivers into the generic IPMI request/response engine. Risks/study notes: the callback table has strict semantics around serialization, non-failing enqueue behavior, and interrupt-context maintenance toggles; `ipmi_demangle_device_id()` defensively validates netfn/cmd/completion code and length, which is a good study point for wire-format parsing.
