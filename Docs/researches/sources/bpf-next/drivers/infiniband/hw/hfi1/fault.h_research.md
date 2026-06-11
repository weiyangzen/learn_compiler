# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/fault.h

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/fault.h`
- Purpose: public interface and conditional compilation wrapper for fault injection support.
- Important symbols: `struct fault` layout under debug-fault configs, and the exported helpers `hfi1_fault_init_debugfs()`, `hfi1_dbg_should_fault_{tx,rx}()`, `hfi1_dbg_fault_suppress_err()`, `hfi1_fault_exit_debugfs()`.
- Dependencies: Linux `fault-inject`, `dcache`, `bitops`, RDMA VT types, and `hfi.h`.
- Integration role: allows datapath code to call fault hooks unconditionally while compiling to stubs when the kernel lacks fault-injection debugfs support.
- Risks: `struct fault` contains large fixed per-opcode arrays and mutable runtime state; callers must assume it may be absent and rely on the wrappers.
- Study notes: the main value is the config split; behavior details are all in `fault.c`.
