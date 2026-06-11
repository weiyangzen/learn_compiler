# Research: sources/bpf-next/tools/testing/selftests/bpf/usdt.h

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/usdt.h`
- Purpose: standalone macro library for defining and triggering USDTs, including semaphore-less, implicit-semaphore, and explicit-semaphore variants, while emitting `.note.stapsdt` metadata compatible with SystemTap/BPF tooling.
- Important symbols/config: public APIs `USDT`, `USDT_WITH_SEMA`, `USDT_IS_ACTIVE`, `USDT_DEFINE_SEMA`, `USDT_DECLARE_SEMA`, `USDT_SEMA_IS_ACTIVE`, `USDT_WITH_EXPLICIT_SEMA`; version macros `USDT_MAJOR_VERSION` etc; architecture-tuned `USDT_ARG_CONSTRAINT` and `USDT_NOP`; heavy internal macro layer for operand counting, inline asm note emission, semaphore placement in `.probes`, and argument encoding.
- Dependencies/integration: pure header, but tightly coupled to compiler inline-asm behavior, ELF note format, tracer expectations, and per-arch operand syntax. It can be used from C and C++, with special signedness machinery for C++.
- Risks: correctness is compiler- and architecture-sensitive; subtle macro branches handle `__VA_OPT__`, register aliases, array arguments, hidden symbol visibility, and note relocations. Explicit warnings in comments note races around activity checks and inability to safely share semaphores across binaries/shared libraries.
- Study notes: this is the ABI-defining file for userspace probe metadata; study the `__usdt_probe` macro and `.note.stapsdt` layout if attach failures or operand decoding bugs matter.
