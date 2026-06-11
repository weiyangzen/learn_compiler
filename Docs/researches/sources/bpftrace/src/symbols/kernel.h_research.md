# Research: sources/bpftrace/src/symbols/kernel.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/kernel.h`
Purpose: interfaces and declarations for kernel symbol/capability discovery. Important symbols: `KernelVersionMethod`, `find_vmlinux`, type aliases `FunctionSet/ModuleSet/ModulesFuncsMap`, abstract `KernelInfo`, CRTP helper `KernelInfoBase`, concrete `KernelInfoImpl`, `KConfig`, and header/cflag utility declarations. Dependencies: `util/result.h`, `util/symbols.h`, `btf/btf.h`, standard containers. Integration role: presents a testable abstraction over kernel traceability/BTF/module queries used by higher layers. Risks/study notes: many methods return pointer-sharing maps (`shared_ptr<FunctionSet>`), so callers should treat returned collections as shared views rather than isolated copies.
