# Research: sources/bpf-next/arch/s390/kernel/vdso/Makefile

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/Makefile`
- Builds the s390 vDSO shared object, stripped image, wrapper object, and generated offset header.
- Splits assembly objects (`obj-vdso`) from C objects (`obj-cvdso`), strips profiling/expoline flags, forces PIC, disables stack protector, and uses `lib/vdso/Makefile.include` checks.
- Links `vdso.so.dbg` with `vdso.lds`, then strips to `vdso.so`; `vdso_wrapper.o` `incbin`s the final blob into the kernel image. `include/generated/vdso-offsets.h` is generated from `nm` output via `gen_vdso_offsets.sh`.
- Integration role: produces the binary consumed by `vdso_wrapper.S` and runtime `vdso.c`.
- Risks/study notes: build flags are ABI-relevant; removing tracing/stack-protector flags is intentional for tiny, self-contained userspace code.
