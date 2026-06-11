# Research: sources/bpf-next/drivers/target/target_core_xcopy.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/target_core_xcopy.c`
- Purpose: provides SPC-4 XCOPY / RECEIVE COPY RESULTS support for generic TCM backends, implementing third-party copy by parsing XCOPY descriptors and issuing internal READ_16/WRITE_16 pass-through I/O.
- Important symbols/config: `struct xcopy_op` (from header) stores parsed operation state; `target_parse_xcopy_cmd()` validates parameter data; `target_xcopy_do_work()` chunks copies by backend limits; `xcopy_pt_cmd` and `xcopy_pt_tfo` emulate a fabric/session for internal pass-through commands.
- Dependencies: uses target core command/session helpers, SCSI protocol constants, workqueues, scatterlist allocation/mapping, and NAA identifier generation (`spc_gen_naa_6h_vendor_specific`) to resolve devices from XCOPY target descriptors.
- Integration role: sits above normal backend I/O and below initiator-visible XCOPY semantics, resolving source/destination devices reachable via the current session and translating copy requests into local read/write operations.
- Risks: only block-to-block segment descriptor `0x02` and target descriptor `0xe4` are supported; device lookup is limited to LUNs visible through the current session; mismatched block sizes abort the operation; error paths convert partial-copy failures into `COPY_ABORTED` style completion.
- Study notes: the parsing order matters: segment descriptors are parsed first to get `stdi/dtdi`, then target descriptors identify local/remote devices. The pass-through plumbing in `target_xcopy_setup_pt_cmd()` and `target_xcopy_issue_pt_cmd()` is the key to how XCOPY reuses normal target execution.
