# Research: sources/cmake/Source/kwsys/testFStream.cxx

## Purpose
`testFStream.cxx` validates kwsys stream wrappers and BOM detection logic across several Unicode encodings.

## Important APIs/Data Structures
It uses `kwsys::ifstream`, `kwsys::ofstream`, `kwsys::fstream`, and `kwsys::FStream::ReadBOM`. The fixture data are organized in `expected_bom`, `expected_bom_data`, and `file_data`, which describe both BOM prefixes and the expected payload bytes for seven sample files.

## Control Flow
`testFStream` runs three helpers. `testNoFile` verifies that opening a missing file yields a false stream. `testBOM` writes each sample to `bom.txt`, reopens it, checks the detected BOM, and validates the subsequent payload bytes. `testBOMIO` repeats the same logic with a read/write `fstream`.

## Dependencies
The source depends on `FStream.hxx`, `kwsysPrivate.h`, standard `<cstring>`, and standard I/O streams.

## Integration Points
This is the dedicated verification point for the kwsys stream abstraction layer. File utilities in `SystemTools.cxx` also rely on kwsys stream wrappers for portable binary copying and text comparison, so regressions here have wider impact.

## Risks
The test is sensitive to stream positioning after BOM detection. Any change in `ReadBOM` that fails to leave the stream at the first payload byte or mishandles binary mode would break multiple cases.

## Test/Build Signals
The executable returns success only if missing-file behavior, BOM identification, and post-BOM payload reads all match the predefined byte patterns in both input-only and read/write stream modes.
