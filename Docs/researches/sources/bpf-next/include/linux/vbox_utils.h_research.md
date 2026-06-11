# Research: sources/bpf-next/include/linux/vbox_utils.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vbox_utils.h`
Purpose: shared utility/logging/HGCM interfaces for VirtualBox guest drivers. Important symbols: `vbg_info/warn/err/debug`, HGCM connect/disconnect/call helpers, status-code conversion, guest-device ref helpers. Dependencies: printk and VirtualBox VMMDev/HGCM types. Integration role: thin common layer between VirtualBox guest core and consumers such as shared-folder support. Risks: `vbg_debug` is macro-mapped to `pr_debug` unless specific debug build conditions hold; HGCM status translation must handle VBox-specific status domain. Study notes: comments emphasize dual logging path to both backdoor and kernel log.
