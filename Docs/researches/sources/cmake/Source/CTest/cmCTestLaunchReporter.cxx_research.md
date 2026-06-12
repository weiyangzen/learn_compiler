# Research: sources/cmake/Source/CTest/cmCTestLaunchReporter.cxx

## Purpose
Generates XML failure/warning fragments and temporary log filenames for `ctest --launch`.

## Important APIs/Data Structures
Key methods are `ComputeFileNames()`, `LoadLabels()`, `SourceMatches()`, `IsError()`, `WriteXML()`, `WriteXMLAction()`, `WriteXMLCommand()`, `WriteXMLResult()`, `WriteXMLLabels()`, `DumpFileToXML()`, `Match()`, and `MatchesFilterPrefix()`. Persistent state includes command metadata, hashed log names, exit status, label set, warning regex lists, and the discovered source directory.

## Control Flow
Construction defaults to passthrough mode, computes initial filenames, and seeds generic warning regexes. When `CTEST_LAUNCH_LOGS` is set, `ComputeFileNames()` flips into logging mode, hashes the working directory plus real command line, and chooses deterministic temp filenames. `WriteXML()` then builds either `error-<hash>.xml` or `warning-<hash>.xml`, serializing action metadata, the full command, result logs, exit conditions, and any labels loaded from `Labels.txt`.

## Dependencies
Depends on `cmCryptoHash` for MD5 naming, `cmGeneratedFileStream` and `cmXMLWriter` for atomic XML generation, `cmSystemTools` for filesystem and path operations, and `cmsys::RegularExpression` for warning matching.

## Integration Points
This file is called by `cmCTestLaunch` after child execution and config loading. It reads per-target labels from the object directory, applies `OptionFilterPrefix` to strip launcher-injected prefixes, and produces XML fragments that downstream CTest dashboard logic can consume.

## Risks
Label matching is a simple path string comparison with an explicit TODO about case sensitivity and relative-path behavior. The log hash is deterministic but depends on current working directory and expanded command arguments, so small environment differences can fragment output across multiple XML files.

## Test/Build Signals
Validation comes from generated `warning-*.xml` / `error-*.xml` files, correct inclusion of stdout/stderr content, and removal of temporary logs in the destructor when not in passthrough mode. Build health depends on the XML and crypto helper APIs remaining stable.
