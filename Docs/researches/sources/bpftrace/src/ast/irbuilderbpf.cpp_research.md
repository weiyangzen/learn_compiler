# Research: sources/bpftrace/src/ast/irbuilderbpf.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/irbuilderbpf.cpp`
- Purpose: implements `IRBuilderBPF`, a bpftrace-specific LLVM IR builder that wraps raw LLVM emission with BPF helper calls, stack/scratch-buffer allocation policy, runtime error reporting, and verifier-aware codegen patterns.
- Important symbols/config: `selectProbeReadHelper()` picks kernel/user/legacy helpers from `AddrSpace`; `CreateAllocaBPF*()` hoists allocas to function entry and enforces small stack allocations; `createAllocation()` switches between stack and global scratch buffers using `bpftrace_.config_->on_stack_limit`; `CreateMemsetBPF()`/`CreateMemcpyBPF()` switch at `>512` bytes to helper-based implementations; `GetType()`/`GetMapValueType()` translate `SizedType` into LLVM layouts; `CreateHelperCall()` records helper-use locations and can mark helpers pure.
- Dependencies: heavy LLVM IR API use (`Module`, `FunctionType`, `StructType`, `BasicBlock`, intrinsics), bpftrace runtime state (`BPFtrace`, `AsyncIds`, global vars/resources/config), architecture helpers (`arch::Host::*`), async event schemas, map types, and Linux BPF helper IDs.
- Integration role: this is the central bridge from semantic AST/codegen passes into verifier-friendly BPF IR. It also embeds runtime diagnostics into ringbuf events, manages per-CPU/global scratch layouts, map access, probe reads, recursion-prevention state, stack capture, register reads, and helper wrappers used by later codegen.
- Risks: many invariants are enforced only by `assert()`/`LOG(BUG)`; helper purity annotations are dangerous if wrong; pointer-width adaptation for traced code vs BPF-side `i64` is subtle; some control-flow helpers create many blocks and depend on correct insertion-point discipline; scratch-buffer indexing relies on `MAX_CPU_ID` being `2^N-1`; warning suppression changes whether helper failures surface.
- Study notes: follow allocation path first (`CreateAllocaBPF` vs `createScratchBuffer`), then helper wrappers (`CreateProbeRead*`, map ops, output), then verifier workarounds (`CreateSafeGEP`, checked div/mod, helper-based memset/memcpy, recursion maps). Header and cpp must be read together because several behaviors are documented only in declarations/comments.
