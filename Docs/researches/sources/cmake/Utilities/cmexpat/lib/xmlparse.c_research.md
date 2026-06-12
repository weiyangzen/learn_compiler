# Research: sources/cmake/Utilities/cmexpat/lib/xmlparse.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c251fce453b0_0001: lines 1-7410
- chunk_6bba377228b0_0002: lines 7411-9216

## Synthesized Findings

### chunk_c251fce453b0_0001 lines 1-7410

# Chunk Research: chunk_c251fce453b0_0001

Source path: `sources/cmake/Utilities/cmexpat/lib/xmlparse.c`
Line range: 1-7410

## Scope

This chunk covers the beginning and majority of Expat's `xmlparse.c`: compile-time feature validation, parser-private data structures, the public parser construction/configuration/parsing API, memory and amplification tracking, the main prolog/content/CDATA/epilog processors, internal entity expansion, attribute normalization, namespace binding, declaration handling, and external entity parser setup. The chunk ends at the start of `setContext`, so DTD/hash/string-pool implementation details are only visible through declarations and call sites here.

## APIs and Entry Points

Public Expat API functions implemented in this chunk include:

- Parser creation and reset: `XML_ParserCreate`, `XML_ParserCreateNS`, `XML_ParserCreate_MM`, `XML_ExternalEntityParserCreate`, `XML_ParserReset`, `XML_ParserFree`.
- Parser options: `XML_SetEncoding`, `XML_UseParserAsHandlerArg`, `XML_UseForeignDTD`, `XML_SetReturnNSTriplet`, `XML_SetUserData`, `XML_SetBase`, `XML_SetParamEntityParsing`, `XML_SetHashSalt`, `XML_SetReparseDeferralEnabled`, billion-laughs and allocation tracker setters under `XML_GE == 1`.
- Handler registration: element, character data, PI, comment, CDATA, default, doctype, entity, notation, namespace, skipped entity, unknown encoding, element declaration, attlist declaration, entity declaration, and XML declaration handlers.
- Parsing and buffers: `XML_Parse`, `XML_ParseBuffer`, `XML_GetBuffer`, `XML_StopParser`, `XML_ResumeParser`, `XML_GetParsingStatus`.
- Introspection and memory helpers: `XML_GetErrorCode`, byte/line/column/context accessors, `XML_FreeContentModel`, `XML_MemMalloc`, `XML_MemRealloc`, `XML_MemFree`, `XML_DefaultCurrent`, `XML_ErrorString`, `XML_ExpatVersion`, `XML_ExpatVersionInfo`, `XML_GetFeatureList`.

Private processors and helpers declared or implemented in this range include `prologInitProcessor`, `prologProcessor`, `contentProcessor`, `externalEntityInitProcessor*`, `externalEntityContentProcessor`, `cdataSectionProcessor`, `ignoreSectionProcessor` under `XML_DTD`, `externalParEntProcessor`, `entityValueProcessor`, `epilogProcessor`, `internalEntityProcessor`, `errorProcessor`, `doProlog`, `doContent`, `doCdataSection`, `doIgnoreSection`, `storeAtts`, `addBinding`, `storeAttributeValue`, `appendAttributeValue`, `storeEntityValue` or `storeSelfEntityValue`, `processEntity`, `getContext`, and the first lines of `setContext`.

## Control Flow

Parser lifecycle starts in `parserCreate`. It selects the memory suite, allocates `XML_ParserStruct`, initializes allocation tracking for root or child parsers, allocates core arrays and data buffers, creates or shares a `DTD`, initializes pools, calls `parserInit`, and configures namespace-aware internal encoding when `nameSep` is provided. `XML_ExternalEntityParserCreate` snapshots selected parent parser fields, creates a child parser sharing or copying DTD state depending on context and `XML_DTD`, restores handlers and options, then switches the child processor to either external general entity initialization or external parameter entity initialization.

Parsing flows through `XML_Parse` or `XML_ParseBuffer`. Both validate parser state, start root parsing once via `startParsing`, mark `finalBuffer`, update byte counters, then call `callProcessor`. `callProcessor` is the central dispatcher: it applies the reparse deferral heuristic for incomplete tokens, calls `parser->m_processor` in a loop, and honors `m_reenter` for internal entity processing without unbounded C recursion. Successful processing updates line/column state and preserves leftover bytes in the parse buffer as needed.

The initial processor sequence is `prologInitProcessor` -> `initializeEncoding` -> `prologProcessor` -> `doProlog`. `doProlog` uses `XmlPrologTok` and `XmlTokenRole` to drive XML declaration, doctype, DTD declaration, external subset, element declaration, attlist, entity, notation, parameter entity, and transition-to-content behavior. On `XML_ROLE_INSTANCE_START`, it switches to `contentProcessor`.

`contentProcessor` delegates to `doContent`, which tokenizes document content using `XmlContentTok`. It handles entity references, start tags, empty elements, end tags, character references, data, CDATA open, PI, comments, and error tokens. Start and empty tags call `storeAtts`, which normalizes attributes, applies defaults, validates namespace declarations, expands namespace-qualified names, detects duplicate attributes, and prepares the application-facing `m_atts` array. End tags validate raw-name matching against `m_tagStack`, invoke the end-element handler, unwind namespace bindings, and switch to `epilogProcessor` when the document element closes.

CDATA and ignore sections are stateful sub-processors. `doCdataSection` may return with `startPtr == NULL` for an incomplete section and install `cdataSectionProcessor`; when the section closes it restores either content or external entity content processing. `doIgnoreSection` does the equivalent for DTD ignore sections under `XML_DTD`, restoring `prologProcessor`.

Internal entity expansion is converted from recursive processing into an explicit linked-list stack. `processEntity` opens an `OPEN_INTERNAL_ENTITY`, records the current tag level, sets entity state, and triggers re-entry for content/prolog entities. `internalEntityProcessor` processes entity text through `doProlog` for parameter entities or `doContent` for general entities, tracks partial progress for suspension/re-entry, then closes entities in LIFO order only after nested entities have completed.

Attribute and entity-value expansion use similar explicit stacks (`m_openAttributeEntities`, `m_openValueEntities`). `storeAttributeValue` and `callStoreEntityValue` loop until there are no open nested entities, while `appendAttributeValue` and `storeEntityValue` tokenize individual ranges and may call `processEntity` for nested internal entities.

## State and Data Structures

`XML_ParserStruct` is the central mutable state. Important groups in this chunk are:

- Buffer state: `m_buffer`, `m_bufferPtr`, `m_bufferEnd`, `m_bufferLim`, `m_parseEndByteIndex`, `m_parseEndPtr`, `m_partialTokenBytesBefore`, `m_lastBufferRequestSize`, and `m_reparseDeferralEnabled`.
- Handler state: many callback pointers plus `m_userData`, `m_handlerArg`, and `m_externalEntityRefHandlerArg`.
- Encoding/tokenizer state: `m_encoding`, `m_initEncoding`, `m_internalEncoding`, `m_protocolEncodingName`, unknown encoding callback data, and `m_prologState`.
- Event/error state: `m_errorCode`, `m_eventPtr`, `m_eventEndPtr`, `m_positionPtr`, `m_position`, and `m_parsingStatus`.
- Element/namespace state: `m_tagLevel`, `m_tagStack`, `m_freeTagList`, `m_inheritedBindings`, `m_freeBindingList`, `m_ns`, `m_ns_triplets`, `m_namespaceSeparator`, `m_nsAtts`, version/power fields, and `m_atts`.
- DTD/declaration state: `m_dtd`, current doctype/declaration fields, `m_declEntity`, `m_declElementType`, `m_declAttributeId`, attribute type flags, base URI, and parameter entity options under `XML_DTD`.
- Entity processing state: three open/free lists for internal content entities, attribute entities, and entity-value entities.
- Security/accounting state under `XML_GE == 1`: direct/indirect byte accounting, allocation tracking, entity depth/open counters, and debug levels.

Private structures introduced here include hash table wrappers (`HASH_TABLE`, `HASH_TABLE_ITER`), namespace `BINDING`/`PREFIX`, element `TAG` and `TAG_NAME`, DTD storage (`DTD`, `ENTITY`, `ELEMENT_TYPE`, `ATTRIBUTE_ID`, `DEFAULT_ATTRIBUTE`), string pools (`STRING_POOL`, `BLOCK`), content model scaffolding, `OPEN_INTERNAL_ENTITY`, and allocation/accounting trackers.

DTD state is split between persistent pools/tables and transient declaration fields. `dtd->keepProcessing`, `hasParamEntityRefs`, `standalone`, `paramEntityRead`, `defaultPrefix`, and content-model scaffolding heavily influence `doProlog`, entity lookup, default attribute definition, and whether skipped/undeclared entities are fatal.

## Dependencies

This chunk depends directly on local Expat headers and tokenizer/role APIs:

- `expat_config.h`, `winconfig.h`, `ascii.h`, `expat.h`, `siphash.h`, `internal.h`, `xmltok.h`, and `xmlrole.h`.
- Tokenizer functions/macros such as `XmlContentTok`, `XmlPrologTok`, `XmlCdataSectionTok`, `XmlIgnoreSectionTok`, `XmlAttributeValueTok`, `XmlEntityValueTok`, `XmlGetAttributes`, `XmlNameLength`, `XmlConvert`, `XmlEncode`, `XmlInitEncoding`, `XmlInitEncodingNS`, `XmlParseXmlDecl`, `XmlTokenRole`, and `XmlUpdatePosition`.
- Hashing via `siphash.h` for randomized namespace attribute duplicate detection and hash table use via later `lookup`/table helper implementations.
- Platform entropy APIs guarded by build macros: `getrandom`/`syscall(SYS_getrandom)`, `/dev/urandom`, `arc4random_buf`, `arc4random`, `rand_s`, `gettimeofday`, and `getpid`.
- Standard C/runtime functions: memory, string, assert, errno, integer limits, math `isnan`, and stdio debugging.

Several helper implementations are only prototyped in this chunk and are resolved later in the file: `dtdCreate`, `dtdReset`, `dtdDestroy`, `dtdCopy`, `copyEntityTable`, hash table helpers, string-pool helpers, content scaffold/model builders, `getElementType`, `copyString`, accounting reports, entity tracking, `getRootParserOf`, and `getDebugLevel`.

## Security and Robustness Notes

The file has multiple hardening layers visible in this chunk:

- Compile-time feature checks reject invalid `XML_GE`, incompatible `XML_DTD`/`XML_GE`, negative `XML_CONTEXT_BYTES`, and builds without an accepted entropy source unless `XML_POOR_ENTROPY` is explicit.
- Hash salt generation prefers strong platform entropy and falls back to time/PID only when configured paths fail or are unavailable. The salt feeds SipHash-based tables and namespace duplicate detection.
- Allocation tracking under `XML_GE == 1` wraps parser-internal allocations with size headers, detects integer overflow, reports debug stats, and can reject heap amplification beyond configured limits.
- Input/entity accounting calls `accountingDiffTolerated` throughout prolog, content, CDATA, ignore section, entity, and attribute value processing to enforce amplification protection.
- Buffer growth, attribute growth, namespace table growth, content model growth, and string buffer expansion all contain explicit integer overflow checks before allocation or shifting.
- Reparse deferral avoids repeatedly scanning incomplete tokens in streaming parse mode, with `m_partialTokenBytesBefore` and available-buffer heuristics.
- Internal entity processing avoids direct recursive C calls by using open-entity lists and `m_reenter`, reducing stack-depth risk for nested entities.
- Namespace binding rejects illegal reserved prefix/URI combinations, disallows undeclaring non-default prefixes, and rejects namespace separator ambiguity when the separator is not an RFC 3986 URI character.

## Risks and Fragile Areas

- `XML_ParserStruct` has broad mutable state, and many public setters silently return when `parser == NULL`; behavioral differences between "silent no-op", `XML_STATUS_ERROR`, and `XML_Error` return values must be preserved for API compatibility.
- `parserCreate` has delicate ownership rules for root parsers, external entity parsers, shared DTDs, custom memory suites, and allocation-tracked parser struct memory. The `XML_DTD` path intentionally prevents child PE parsers from destroying shared DTD state.
- Some public memory APIs deliberately bypass allocation tracking (`XML_MemMalloc`, parser input buffer allocation, content model allocation). Changing those paths could break ABI expectations or application ownership assumptions.
- `storeAtts` uses `attId->name[-1]` as a temporary duplicate/specified flag and must clear flags on all non-error completion paths. Error paths before cleanup can leave state only if parsing aborts; retry/reset behavior depends on later DTD cleanup.
- Namespace expansion mutates/reuses binding URI buffers and updates open tag names pointing into those buffers. This is efficient but sensitive to pointer aliasing and realloc updates.
- Re-entry and suspension semantics are subtle: processors often return `XML_ERROR_NONE` with `nextPtr` set so `callProcessor` can re-enter or the caller can resume later. Incorrect `m_reenter`, `m_processor`, or `m_parsingStatus` updates can cause missed tokens, duplicate callbacks, or unexpected abort errors.
- Entity expansion maintains separate stacks for content, attributes, and entity values. Each stack uses `entity->open`, `hasMore`, and `processed`; cross-use of an `ENTITY` through multiple paths is guarded but remains a high-risk area for recursion, async entity, and suspension bugs.
- `doProlog` is a very large role switch that couples DTD state, external entity callbacks, declaration callbacks, default handler suppression, and content-model scaffolding. Small changes can affect handler ordering and `eventPtr`/`eventEndPtr` diagnostics.
- Many code paths are conditionally compiled under `XML_DTD`, `XML_GE`, `XML_NS`, `XML_ATTR_INFO`, `XML_UNICODE`, and `XML_CONTEXT_BYTES`; behavior and even available APIs vary by build configuration.

## Unresolved Cross-Chunk References

- `setContext` begins at line 7404 and continues beyond this chunk. Its full parsing of external entity context strings, namespace binding restoration, and open entity reconstruction must be reviewed in the next chunk.
- DTD lifecycle and copy behavior (`dtdCreate`, `dtdReset`, `dtdDestroy`, `dtdCopy`, `copyEntityTable`) are only called here; their allocation, sharing, and reset details are later in the file.
- Hash table semantics (`lookup`, `hashTable*`, `copy_salt_to_sipkey`, `keylen`) are needed to fully evaluate collision resistance, ownership of interned names, and `name[-1]` storage assumptions.
- String-pool allocation and lifetime (`poolInit`, `poolGrow`, `poolAppend`, `poolStoreString`, `poolCopyString`, `poolFinish`, `poolDiscard`, `poolClear`, `poolDestroy`) are central to almost every function here but implemented after this chunk.
- Content model scaffold helpers (`nextScaffoldPart`, `build_model`) determine whether `doProlog`'s element declaration handling produces correct `XML_Content` trees and frees/reuses scaffold memory safely.
- `getElementType`, `copyString`, `normalizePublicId`, and line-ending normalization callers continue to rely on helper behavior outside this slice.
- Accounting/entity debug helpers (`accountingGetCurrentAmplification`, `accountingReportStats`, `accountingOnAbort`, `accountingReportDiff`, `accountingDiffTolerated`, `entityTracking*`, `getRootParserOf`, `getDebugLevel`) are declared here and called extensively, but their policies and side effects are resolved later.


### chunk_6bba377228b0_0002 lines 7411-9216

# Chunk Research: chunk_6bba377228b0_0002

Source path: `sources/cmake/Utilities/cmexpat/lib/xmlparse.c`
Line range: 7411-9216

## Overview

This chunk is the utility tail of Expat's `xmlparse.c`. It begins inside the body of `setContext` and then defines DTD lifecycle/copy helpers, the internal open-addressed hash table, string-pool allocation routines, content-model scaffold conversion, parser-root lookup, XML_GE accounting/entity debug helpers, byte-printing support for diagnostics, and environment-variable debug-level parsing.

The code is mostly private static infrastructure. The only non-static visible functions in this range are `testingAccountingGetCountBytesDirect`, `testingAccountingGetCountBytesIndirect`, and, under `XML_GE == 1`, `unsignedCharToPrintable`.

## APIs

- `setContext` tail, lines 7411-7466: parses an external-entity context string. Entity names separated by `CONTEXT_SEP` are looked up in `dtd->generalEntities` and marked `open`; namespace prefix bindings of the form `prefix=uri` or `=uri` are recreated with `addBinding` into `parser->m_inheritedBindings`.
- `normalizePublicId`, lines 7468-7487: normalizes an XML public identifier in place by folding spaces, CR, and LF to single spaces and trimming a trailing space.
- `dtdCreate`, `dtdReset`, `dtdDestroy`, lines 7489-7587: allocate, reset, and free the parser's `DTD` object, including hash tables, pools, default prefix state, content-model scaffold state, and XML_DTD parameter-entity fields.
- `dtdCopy`, lines 7592-7726: deep-copies prefixes, attribute IDs, element types/default attributes, and entity tables from an old DTD into an already initialized new DTD. It intentionally shallow-copies content-model scaffold pointers and counters.
- `copyEntityTable`, lines 7728-7789: copies one entity hash table, preserving external entity `systemId`, `base`, `publicId`, `notation`, and internal entity text fields. It caches repeated `base` strings during copy.
- Hash helpers, lines 7791-7956: `keyeq`, `keylen`, `copy_salt_to_sipkey`, `hash`, `lookup`, and hash-table init/clear/destroy/iterator functions implement SipHash-keyed lookup over `HASH_TABLE`.
- String pool helpers, lines 7958-8206: initialize, clear, destroy, append converted bytes, copy XML strings, store zero-terminated converted strings, compute safe block allocation sizes, and grow/reuse pool blocks.
- Content model helpers, lines 8208-8433: `nextScaffoldPart` appends a `CONTENT_SCAFFOLD` node and links it into its parent; `build_model` converts the scaffold tree into a public `XML_Content` array plus inline name strings; `getElementType` interns an element name and initializes namespace prefix metadata.
- `copyString`, lines 8435-8454: mallocs a parser-owned copy of a NUL-terminated `XML_Char` string.
- XML_GE accounting and entity debug helpers, lines 8456-8654: calculate input amplification, report accounting stats/diffs, update direct/indirect byte counts, expose testing counters, and track entity open/close depth.
- `getRootParserOf`, lines 8656-8669: walks `m_parentParser` to the root parser and optionally returns the nesting distance.
- `unsignedCharToPrintable`, lines 8671-9197 under `XML_GE == 1`: maps all 256 byte values to printable diagnostic strings.
- `getDebugLevel`, lines 9199-9216: reads an environment variable with `getenv`/`strtoul`, returning the default for unset, invalid, or partially parsed values.

## Control Flow

`setContext` scans the context string with `context` and `s`. Separator or NUL terminates a buffered entity name and causes a non-creating lookup; `=` switches into namespace binding mode, resolves or creates the `PREFIX`, copies the URI to `m_tempPool`, and calls `addBinding`; otherwise characters accumulate in the temporary pool.

DTD lifecycle flow is linear: creation initializes all tables and pools, reset first frees per-element `defaultAtts`, clears tables and pools for reuse, then resets scaffold and processing flags, and destroy frees the same resources permanently. `dtdDestroy` frees `scaffIndex` and `scaffold` only for document-entity DTDs, matching the external-parameter-entity sharing model outside this chunk.

`dtdCopy` runs in table order: prefixes first, then attributes, then elements/default attributes, then general and parameter entity tables. Attribute and element pointer fields are re-resolved through the new tables with `lookup(..., createSize=0)` after copied names have been inserted. Scaffold fields are copied by pointer, not rebuilt.

`lookup` lazily allocates a 64-slot table, probes with a SipHash-derived initial index and odd double-hash step, returns an existing entry on key equality, and grows when the table is half full. Growth allocates a doubled vector, rehashes existing `NAMED` pointers, frees the old vector, then inserts the new zeroed object.

String-pool flow is append-oriented. `poolClear` moves active blocks to `freeBlocks`; `poolGrow` first reuses a free block if possible, otherwise reallocates the current first block when the current string starts at that block, or allocates a new larger block and copies the pending string fragment. `poolFinish` and `poolDiscard` are macros outside this range that commit or rewind the current pending string.

`nextScaffoldPart` lazily allocates `scaffIndex`, grows `scaffold` as needed, appends a zeroed node, and if inside a nested group links the new node as the parent's first/last child or next sibling. `build_model` then avoids recursion by storing pending source scaffold indices in the `numchildren` field of the output array until each destination slot is processed.

Accounting control first ignores token kinds whose `after` pointer may be invalid, then skips already accounted bytes, resolves the root parser, chooses the direct or indirect counter, checks for counter overflow, adds `after - before`, computes amplification, and returns whether the activation threshold or amplification limit still tolerates the input.

## State

Major state mutated by this chunk includes:

- `parser->m_tempPool` while reconstructing contexts and names.
- `parser->m_inheritedBindings` via `addBinding` in `setContext`.
- `ENTITY.open` flags for general entities restored from context.
- `DTD` tables: `generalEntities`, `paramEntities`, `elementTypes`, `attributeIds`, and `prefixes`.
- `DTD` pools: `pool` for persistent names/defaults and `entityValuePool` for entity value storage.
- `DTD` scaffold fields: `scaffold`, `scaffIndex`, `scaffCount`, `scaffSize`, `scaffLevel`, `contentStringLen`, and `in_eldecl`.
- `HASH_TABLE` state: `v`, `size`, `power`, `used`, and its allocator owner `parser`.
- `STRING_POOL` state: active `blocks`, reusable `freeBlocks`, and current string pointers `start`, `ptr`, and `end`.
- Root parser XML_GE state: `m_accounting.countBytesDirect`, `m_accounting.countBytesIndirect`, and `m_entity_stats` counters/depths.

Memory ownership is split deliberately. Hash-table entries are allocated with the table's stored parser allocator and freed by table clear/destroy. Persistent DTD strings live in DTD pools. `build_model` allocates with `parser->m_mem.malloc_fcn` rather than `MALLOC` so callers using `XML_FreeContentModel`, plain `free`, or the configured free function remain compatible. `dtdCopy` deep-copies most DTD-owned data but shares scaffold arrays with the old DTD.

## Dependencies

This chunk depends on earlier declarations for `XML_ParserStruct`, `DTD`, `ENTITY`, `PREFIX`, `ATTRIBUTE_ID`, `ELEMENT_TYPE`, `DEFAULT_ATTRIBUTE`, `CONTENT_SCAFFOLD`, `HASH_TABLE`, `STRING_POOL`, `BLOCK`, `ACCOUNTING`, `ENTITY_STATS`, and `enum XML_Account`.

It calls or uses helpers/macros defined outside this range: `MALLOC`, `REALLOC`, `FREE`, `poolAppendChar`, `poolStart`, `poolLength`, `poolDiscard`, `poolFinish`, `addBinding`, `setElementTypePrefix`, `XmlConvert`, `get_hash_secret_salt`, `sip24_init`, `sip24_update`, `sip24_final`, `XML_T`, `ASCII_EQUALS`, `CONTEXT_SEP`, `INIT_BLOCK_SIZE`, `INIT_SCAFFOLD_ELEMENTS`, `XML_TOK_*`, and format macros such as `EXPAT_FMT_ULL`.

Important caller dependencies visible from cross-references outside the chunk:

- Parser creation initializes DTDs with `dtdCreate`, copies encoding names with `copyString`, and reads debug levels with `getDebugLevel`.
- External entity parser creation uses `dtdCopy` and `setContext`; comments outside this chunk state the new parser shares the old hash salt so copied/new tables can be looked up consistently.
- Parser reset and free call `dtdReset` and `dtdDestroy`.
- Prolog/entity parsing calls `normalizePublicId`, `getElementType`, `nextScaffoldPart`, and `build_model`.
- Content/prolog/entity processors call `accountingDiffTolerated`; entity expansion paths call `entityTrackingOnOpen` and `entityTrackingOnClose`.

Preprocessor dependencies matter. XML_DTD adds parameter-entity table handling and shared-DTD behavior. XML_GE gates accounting, entity tracking, testing counter accessors, and `unsignedCharToPrintable`. XML_UNICODE changes entity debug output to hide the raw entity name.

## Risks

- `setContext` starts before this chunk, so the initial setup and complete context-string contract are cross-chunk. Misunderstanding the context format could corrupt inherited namespace bindings or leave entity `open` flags wrong.
- `dtdCopy` uses `oldParser` for `lookup` into new tables. This is intentional because external entity parser creation preserves the hash salt, but changing parser/hash-salt sequencing outside this chunk would break lookups.
- `dtdCopy` shallow-copies scaffold pointers; `dtdDestroy` only frees scaffold storage for document-entity DTDs. Any ownership change outside this chunk risks leaks or double frees.
- Several copy paths return failure after partial allocation. Cleanup is delegated to callers that destroy the partially built parser/DTD; callers must continue to do that.
- `lookup` relies on table sizes being powers of two and on the probe step fitting in `unsigned char`. The implementation grows from `INIT_POWER` and checks invalid shifts/size overflow, but changing table power limits or probe macros could cause infinite probing or clustering.
- String pool pointer arithmetic assumes `start`, `ptr`, and `end` are internally consistent. The code contains defensive overflow/corruption checks, but user callbacks that corrupt parser internals would still be fatal.
- `poolCopyStringN` copies exactly `n` XML characters and does not append NUL. That is correct for internal entity text copies here, but unsafe if reused as a generic string-copy API.
- `build_model` uses `XML_Content.numchildren` temporarily as a job queue. Any code inspecting the output array before the loop completes would see invalid data; the current function keeps that state private.
- Accounting uses `ptrdiff_t bytesMore = after - before` after filtering unsafe token kinds. Callers must pass ordered pointers within the same buffer for all accounted tokens.
- `entityTrackingOnClose` decrements `currentDepth` without a local underflow guard; correctness depends on balanced open/close calls in parsing paths.
- `getDebugLevel` accepts any `strtoul` value that fully parses, with no upper bound in this helper. Callers must interpret large debug levels safely.

## Unresolved Cross-Chunk References

- The first lines of `setContext`, including the function signature and setup before line 7411, are outside this chunk.
- The exact layout of context strings produced by `getContext` is outside the requested range, though this chunk consumes entity names, `CONTEXT_SEP`, and prefix URI bindings from that format.
- Struct definitions and most macros used here are outside this chunk and must be merged from earlier research for a complete type/ownership model.
- Callers that guarantee cleanup after partial `dtdCopy`, `copyEntityTable`, `poolGrow`, or `build_model` failure are outside this chunk.
- The complete external entity parser creation sequence that preserves hash salt before `dtdCopy` and sets parent/root relationships is outside this chunk.
- The parser paths that update `dtd->scaffLevel`, `dtd->contentStringLen`, scaffold node `type`, `quant`, and `name` are outside this chunk.
- Public configuration APIs that set accounting thresholds and allocation tracking are outside this chunk.

