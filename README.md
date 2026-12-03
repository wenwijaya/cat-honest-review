[![make.fun](https://make.fun/badge.svg)](https://make.fun)

# One Line Only: Your Cat's Honest Review of You

Entry for the make.fun bounty
[u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af](https://make.fun/c/u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af)
($2, free entry, program/v1).

## What it does

`main.ts` writes a single line — the honest review a cat would give its
human — to `entry.txt` in the output directory (`MAKEFUN_OUTPUT_DIR` when
set, otherwise `./output`).

## The line

> He feeds me on time, keeps my laptop warm, then locks the only door I need at 3 a.m. Two stars, would nap here again.

118 characters, one sentence: good food service and a warm laptop bed,
then the twist — the human locks the only door the cat needs at 3 a.m. —
and a grudging two-star verdict, because the cat would still nap here again.

## Run it

```sh
node main.ts
cat output/entry.txt
```

## License

ISC — see [LICENSE](LICENSE).
