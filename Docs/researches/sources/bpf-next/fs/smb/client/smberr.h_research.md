# Research: sources/bpf-next/fs/smb/client/smberr.h

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smberr.h`
- Purpose: DOS/SMB error-class and error-code definitions plus the `smb_to_posix_error` mapping record type.
- Important symbols/configuration:
  - Error classes: `SUCCESS`, `ERRDOS`, `ERRSRV`, `ERRHRD`, `ERRCMD`.
  - Large catalog of classic SMB error constants annotated with intended Linux errno mappings in comments.
  - Includes internal pseudo-errors used for passthrough from NT status to POSIX (`ERRsymlink`, `ErrTooManyLinks`).
- Dependencies: none beyond basic integer types; this is a shared constants header.
- Integration role: input data for error translation logic such as `map_smb2_to_linux_error()` declared in `smb2proto.h`.
- Risks:
  - Comments carry semantic mapping intent; changing numeric values or errno expectations would affect error translation behavior.
  - Mixes wire-visible and internal-only codes, so consumers must distinguish them correctly.
- Study notes: useful as a reference when reading SMB2 status/error mapping paths, but the actual translation tables/functions are outside the provided subset.
