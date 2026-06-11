# Research: sources/bpf-next/arch/s390/kvm/priv.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/priv.c`
- Purpose: emulates or dispatches intercepted privileged instructions for s390 guests.
- Important symbols: instruction handlers for facilities and privileged ops, including `handle_ri`, `handle_gs`, `handle_set_clock`, prefix ops, storage-key ops (`handle_iske`, `handle_rrbe`, `handle_sske`), I/O-related ops (`handle_tpi`, `handle_tsch`, `handle_io_inst`), PQAP, STSI/STFL/STIDP, PSW loads, PFMF/ESSA, control-register loads/stores, TPROT, and SCKPF/PTFF. Dispatchers: `kvm_s390_handle_aa/b2/b9/eb/e3/e5/01`, plus exported `is_valid_psw`, `kvm_s390_skey_check_enable`.
- Dependencies: guest memory access helpers (`read_guest`, `write_guest`, `write_guest_lc`), MMU/dat helpers, facility tests, tracepoints, interrupt injection helpers, PV state queries, and gmap/address translation code.
- Integration role: this is the main architectural emulation layer when SIE does not interpret an instruction. It either lazily enables hardware interpretation bits, fully emulates behavior in-kernel, or prepares a userspace exit (`-EREMOTE`, `-EOPNOTSUPP`) for CSS/STSI/SIGP-like higher-level handling.
- Risks: many handlers mix architectural validation, guest address translation, storage-key semantics, and lock ordering. `handle_set_clock()` explicitly uses a retry path to avoid vcpu-lock vs kvm-lock inversion. ESSA/SSKE/PFMF loops retry on `-ENOMEM` MMU-cache pressure, so logic bugs here can livelock.
- Study notes: the dispatch functions are the best map of intercepted opcode families. For each instruction, watch for three recurring outcomes: inject a program interrupt, retry by rewinding PSW, or exit to userspace.
