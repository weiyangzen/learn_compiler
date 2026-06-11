# Research: sources/bpf-next/arch/x86/kvm/vmx/tdx_errno.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/tdx_errno.h`
- Purpose: symbolic SEAMCALL status/error codes and operand IDs.
- Important symbols: `TDX_SEAMCALL_STATUS_MASK`, fatal/non-recoverable codes, retry/busy codes like `TDX_OPERAND_BUSY`, metadata/readability errors, and operand IDs such as `TDX_OPERAND_ID_TDR`.
- Dependencies/config: standalone constants header.
- Integration role: lets `tdx.c` decode TDX module return values into KVM behavior, warnings, retry loops, or userspace-visible errors.
- Risks: callers often compare masked status and sometimes preserve low bits as operand detail; mixing full-code and masked-code comparisons incorrectly would be subtle.
- Study notes: useful to keep open while reading `TDX_BUG_ON`, retry loops, and ioctl setup paths.
