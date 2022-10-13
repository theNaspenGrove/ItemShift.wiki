ItemShift has 3 configuration options. `level-cost`, `mending-multiplier`, and `nugget-cost`. You'll find explanations of them below. 

## level-cost
The base cost that is needed to shift items.  
`default: 1`

## mending-multiplier
The multiplier applied to the cost when mending is on the tool.  
If the level-cost is 2 and the mending-multiplier is 3, then the full cost to shift the items and mend the tool will be 8. 2 xp for shifting and 6 xp as a second cost for mending.  
`default: 5`
## nugget-cost
The cost of golden nuggets for each item shift operation when using a non-golden tool.  
`default-1`
## Default Config
```
level-cost: 1
mending-multiplier: 5
nugget-cost: 1
```
