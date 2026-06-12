# Research: sources/gcc/contrib/compare-lto

## Purpose
Compares two object files in LTO-focused scenarios, ignoring differences caused by `.gnu.lto_.opts` sections and, for PE-COFF executables, timestamped leading bytes. It is a lighter specialization of the compare-debug workflow.

## Important APIs/data structures
- Optional `-p|--preserve` flag for temp-file retention.
- Generated stripped-copy suffixes `suf1` and `suf2`.
- Section-header tool probe over `objdump`, `readelf`, and `eu-readelf`.
- LTO option section list `".gnu.lto_.opts"`.

## Control flow
After validating two input files, the script first compares them byte-for-byte. On mismatch it probes for a section-inspection tool. If no tool is found or either file contains a `.gnu.lto_.opts` section, it attempts to remove that section from both files using `objcopy` or `strip`, then compares the normalized copies.

If the files do not appear to be in the LTO-options case, the fallback path assumes PE-COFF timestamp noise: it uses `cmp -i 256` on either the provided `.exe` files or sibling `.exe` paths to ignore the first 256 bytes. Cleanup then removes temporary normalized copies unless preservation was requested.

## Dependencies
- POSIX shell, `cmp`, `objcopy` or `strip`, `objdump`/`readelf`/`eu-readelf`, `cp`.

## Integration points
- Used in GCC LTO bootstrap/compare workflows where option-note sections or executable timestamps would otherwise cause false mismatches.
- Conceptually paired with `compare-debug` but scoped more narrowly to LTO artifacts.

## Risks
- The PE-COFF fallback is heuristic and assumes timestamp noise is confined to the first 256 bytes.
- If section-removal tools are unavailable, the script can report mismatches even when differences are benign.
- Temporary files are created next to the inputs and rely on shell traps for cleanup.

## Test/build signals
- Exit status `0` indicates exact or normalized equivalence.
- The stderr message `stripping off LTO option section, then retrying` signals the LTO-normalization path.
- Successful PE-COFF comparison after `cmp -i 256` is an implicit sign that only executable timestamp bytes differed.
