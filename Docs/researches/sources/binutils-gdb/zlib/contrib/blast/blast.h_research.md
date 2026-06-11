# Research: sources/binutils-gdb/zlib/contrib/blast/blast.h

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/blast/blast.h`
- Purpose: public interface for the `blast` decompressor.
- Important symbols: callback typedefs `blast_in`, `blast_out`, and `int blast(...)`; documents return codes `2,1,0,-1,-2,-3`.
- Dependencies: none beyond basic C types.
- Integration role: ABI contract for embedding the PKWare DCL decoder in applications.
- Risks/study notes: contract is callback-centric and explicitly supports priming with initial input via `left`/`in`. Output callback must tolerate chunk sizes up to 4096.
