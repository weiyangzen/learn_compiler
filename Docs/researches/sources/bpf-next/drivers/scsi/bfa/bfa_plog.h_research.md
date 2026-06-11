# Research: sources/bpf-next/drivers/scsi/bfa/bfa_plog.h

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_plog.h`
- Purpose: declares the per-port circular logging facility used for structured driver/FC event logging.
- Important symbols/configuration: `struct bfa_plog_rec_s` is the fixed-size log record; `struct bfa_plog_s` stores signature, enable flag, tick/head/tail, and 256 records; `enum bfa_plog_mid` and `enum bfa_plog_eid` define stable module/event IDs; `BFA_PL_LOG_REC_INCR()` manages ring advancement.
- Dependencies: includes `bfa_fc.h` and `bfa_defs.h`; logging APIs accept `struct fchs_s` and service enums visible in FC-facing code.
- Integration role: provides a stable binary/diagnostic record format that other modules can emit through `bfa_plog_str()`, `bfa_plog_intarr()`, and FC-header logging helpers.
- ABI/binary-tooling relevance: fixed field sizes, the `BFA_PL_SIG_STR` signature, and stable enum append-only guidance imply external tooling or userland decoders consume this buffer format.
- Risks: append-only enum comments indicate versioning sensitivity; string/int union layout and fixed field lengths constrain extensibility; consumers must interpret `log_type` and `log_num_ints` correctly.
- Study notes: this is a diagnostics surface, not control-path logic. The enum comments are important because they show the intended compatibility contract with external trace utilities.
