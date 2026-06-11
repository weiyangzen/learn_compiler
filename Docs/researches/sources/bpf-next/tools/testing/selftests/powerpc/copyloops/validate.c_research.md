# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/validate.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/validate.c`
Purpose: stress-test copy routines for correctness, redzone preservation, and return-value conventions over many lengths and alignments. Important symbols are `COPY_LOOP`, `BUFLEN`, `POISON`, `VMX_COPY_THRESHOLD` for VMX builds, and `do_one()` which checks copied bytes and untouched guard regions. Integration is the main non-fault correctness harness for the copyloop assembly family; risk is that it accepts either `0` or destination-pointer returns, matching the mixed conventions of the copied routines.
