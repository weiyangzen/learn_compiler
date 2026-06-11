# Research: sources/binutils-gdb/gdb/i386-linux-tdep.h

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-linux-tdep.h`
- Purpose: Linux/i386 public tdep declarations and extra register-number definitions.
- Important symbols: `enum i386_linux_regnum` defining `I386_LINUX_ORIG_EAX_REGNUM` and `I386_LINUX_TLS_GDT_{0,1,2}`; `I386_LINUX_NUM_REGS`; `i386_linux_core_read_xsave_info`; `i386_linux_core_read_x86_xsave_layout`; `i386_linux_gregset_reg_offset`; inline `i386_is_tls_regnum_p`.
- Dependencies: `x86-xstate.h`, base `i386-tdep.h`.
- Integration role: shared contract between Linux native and Linux tdep code for extra pseudo-register numbering and XSAVE/core support.
- Risks: enum ordering is explicitly ABI-stable for remote/native interoperability; comments warn new entries must precede `I386_LINUX_NUM_REGS`.
- Study notes: `orig_eax` is not a cosmetic pseudo-register here; Linux code uses it to prevent incorrect syscall restart when GDB changes `%eip`.
