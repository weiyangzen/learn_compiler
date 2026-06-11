# Research: sources/bpf-next/lib/crypto/mpi/mpicoder.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpicoder.c`
Purpose: encode/decode MPIs between internal limb format and big-endian byte or scatterlist representations. Important symbols/config: `MAX_EXTERN_MPI_BITS` caps inputs at 16384 bits; core routines are `mpi_read_raw_data()`, `mpi_read_from_buffer()`, `mpi_read_buffer()`, `mpi_get_buffer()`, `mpi_write_to_sgl()`, and `mpi_read_raw_from_sgl()`. Dependencies/integration: uses `count_leading_zeros`, endian conversion helpers, scatterlist iterators, `mpi_get_size()`, and limb-width-dependent packing with `BYTES_PER_MPI_LIMB`. Risks/study notes: this code strips leading zero bytes, tracks `nbits`, and assumes only 4- or 8-byte limbs; study both flat-buffer and scatterlist flows because they mirror each other but not perfectly.
