# Research: sources/bpf-next/drivers/message/fusion/mptctl.h

Source group: `group-002282-702d2dff452a`
Grouped report: `Docs/researches/groups/group-002282-702d2dff452a_research.md`

## `sources/bpf-next/drivers/message/fusion/mptctl.h`
- Public ioctl ABI for `/dev/mptctl`. This header defines ioctl numbers, versioned adapter-info structs, target/event/test/reset payloads, firmware transfer structs, generic MPI pass-through structs, and HP/Compaq compatibility ioctls.
- Important symbols/configuration: ioctl numbers under `MPT_MAGIC_NUMBER 'm'`; versioned `MPTIOCINFO`, `MPTIOCINFO1`, `MPTIOCINFO2`; pass-through commands `MPTCOMMAND` and `MPTFWDOWNLOAD`; compat-only `MPTCOMMAND32`/`MPTFWDOWNLOAD32`; HP ioctls `HP_GETHOSTINFO` and `HP_GETTARGETINFO`.
- ABI-relevant structures: `mpt_ioctl_header` carries adapter/port/size routing; `mpt_ioctl_command` embeds pointer fields plus inline request frame bytes (`MF[1]`); `mpt_ioctl_targetinfo` and `mpt_ioctl_eventreport` use classic one-element trailing arrays; `mpt_ioctl_iocinfo_rev0/rev1/current` preserve historical layout differences; `hp_host_info*_t` and `hp_target_info_t` are separate legacy interfaces.
- Dependencies: kernel builds add compat-only 32-bit translation structs; userspace builds get a local `MPT_IOCTL_EVENTS` typedef. The ABI depends directly on the layout and widths of these structs, so alignment comments are part of the interface contract.
- Integration role: `mptctl.c` treats this header as the userspace contract and contains explicit size checks and translation for older and compat forms.
- Risks/study notes: this is a legacy ioctl ABI with embedded pointers and variable-length tails, so 32/64-bit compatibility and exact structure sizing matter. The comments note prior alignment problems on IA64/SPARC. Any ABI change would require new ioctl numbers or explicit compatibility handling.
