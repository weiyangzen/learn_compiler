# Research: sources/cmake/Source/kwsys/testEncode.c

## Purpose
`testEncode.c` is a focused C-side validation of the kwsys MD5 API.

## Important APIs/Data Structures
It uses the opaque `kwsysMD5` type plus `kwsysMD5_New`, `kwsysMD5_Delete`, `kwsysMD5_Initialize`, `kwsysMD5_Append`, `kwsysMD5_Finalize`, `kwsysMD5_FinalizeHex`, and `kwsysMD5_DigestToHex`. Two fixed input/output vectors provide the expected digests.

## Control Flow
`testEncode` allocates an MD5 context, runs `testMD5_1` and `testMD5_2`, ORs their failure bits into `result`, deletes the context, and returns the accumulated status. Each helper computes a digest in a slightly different API style and compares the hex output with a hard-coded expected hash.

## Dependencies
The source depends on `MD5.h`, C stdio, and `strcmp`.

## Integration Points
This file is a direct API-level consumer of the C MD5 implementation. It complements the C++-side encoding tests by exercising the plain C hash interface.

## Risks
The test assumes exact known hashes and fixed string lengths. Any API change around negative-length handling in `Append`, binary digest formatting, or output buffer conventions would break it.

## Test/Build Signals
A passing run prints expected and actual digest lines but returns `0` only if both MD5 workflows match the known hash values exactly.
