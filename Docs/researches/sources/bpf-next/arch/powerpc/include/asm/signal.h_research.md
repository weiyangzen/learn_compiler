# Research: sources/bpf-next/arch/powerpc/include/asm/signal.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/signal.h`
- Signal/resume support declarations.
- It marks `__ARCH_HAS_SA_RESTORER`, includes UAPI signal/ptrace layouts, declares `do_notify_resume()`, and exposes helpers returning minimum signal-frame size for 32-bit, 64-bit, native, and compat paths.
- Integration role is architecture-specific signal delivery, return, and restart machinery.
- Study note: the separate min-frame helpers are important when auditing mixed 32/64-bit ABI support.
